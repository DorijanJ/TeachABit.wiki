## Stvaranje modela (bez relacija) i ažuriranje baze podataka

Primjer za model nazvan "Zadatak":
  - U folderu "TeachABit.Model/Model/{DomenaModela}" napraviti klasu "Zadatak.cs" koja mora biti public.
  - Neka je {DomenaModela} ime domene kojoj pripada neki model, ovo je čisto zbog bolje preglednosti Model foldera. (npr. u domenu Forum pripadaju modeli ForumPost, ForumPostComment, a u domenu Zadatak pripada Zadatak)
  - Neka imena modela i imena domene uvijek budu hrvatske riječi u jednini bez dijakritičkih znakova (npr. Tecaj, Radionica)
  - Dodati polja u klasu, označiti primary key.
  - Neka polja budu riječi na hrvatskom sa istim pravilima kao ime modela.
  - Označiti klasu sa Table, ime tablice je isto kao ime modela.
```c#
[Table("Zadatak")]
public class Zadatak
{
    [Key]
    public int Id {get; set;}
    public string Naziv {get; set;}
}
```
  - Dodati DbSet u TeachABitContext.cs. Neka se DbSet zove isto kao model ali u množini.

```c#
public class TeachABitContext(DbContextOptions options) : IdentityDbContext<AppUser>(options)
{
    public DbSet<Zadatak> Zadatci {get; set;}

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);
    }
}
```

  - Stvoriti migration i ažurirati bazu (terminal pozicioniran u folder "TeachABit/src").
  - Neka {ImeMigracije} bude kratki PascalCase opis promjene na bazi, ovdje bi primjer bio "AddedZadatak".

```console
dotnet ef migrations add {ImeMigracije} -s TeachABit.API -p TeachABit.Model
dotnet ef database update -s TeachABit.API -p TeachABit.Model
```

## Stvaranje DTO-a

Primjer za ZadatakDto.cs:
 - U folderu "TeachABit.Model/DTOs/{DomenaModela}" napraviti klasu ZadatakDto.cs koja mora biti public.
 - {DomenaModela} ima istu ulogu kao kod modela.
 - Ova klasa sadrži sva polja koja se koriste pri komunikaciji sa frontendom. (npr. za model AppUser koji u sebi sadrži polje PasswordHash na frontend možemo vratiti AppUserDto koji ima samo polja Id, UserName i Email).
```c#
public class ZadatakDto.cs
{
    public string Naziv {get; set;}
}
```
## Repository layer
 - Unutar foldera "TeachABit.Repository/Repositories/{DomenaRepozitorija}" napraviti klasu {DomenaRepozitorija}Repository.cs. (npr. TecajRepository).
 - Unutar istog foldera napraviti interface I{DomenaRepozitorija}Repository.cs (npr. IZadatciRepository) kojeg će repozitorij implementirati.
 - {DomenaRepozitorija} ima istu ulogu kao kod modela, ali je u **množini**. (ne mora nužno biti ista).

Primjer za ZadatciRepository.cs i IZadatciRepository.cs:
 - IZadatciRepository.cs
    - svaka metoda će biti asinkrona jer radi sa bazom podataka pa vraća tip Task<>.
    - metode repozitorij sloja **uvijek** rade s modelima a **nikad** s DTO klasama.
```c#
 public interface IZadatciRepository
 {
     Task<List<Zadatak>> GetZadatakList();
     Task<Zadatak> GetZadatak(int id);
     Task<Zadatak> CreateZadatak(Zadatak zadatak);
     Task<Zadatak> UpdateZadatak(Zadatak zadatak);
     Task DeleteZadatak(int id);
 }
```
 - ZadatciRepository.cs
    - svaki repozitorij mora kroz konstruktor stvoriti polje _context kako bi imao pristup bazi na sljedeći način:
```c#
 public class ZadatciRepository(TeachABitContext context) : IZadatciRepository
 {
       private readonly TeachABitContext _context = context;

       public async Task<List<Zadatak>> GetZadatakList()
       {
          return await _context.Zadatci.ToListAsync();
       }
       // Vraća tip Zadatak? jer postoji mogućnost vraćacanja null vrijednosti ako ne postoji podatak sa zadanim id-om.
       public async Task<Zadatak?> GetZadatak(int id)
       {
          return await _context.Zadatak.FirstOrDefaultAsync(x => x.Id == id);
       }
       public async Task<Zadatak> CreateZadatak(Zadatak zadatak)
       {
          Zadatak createdZadatak = await _context.Zadatci.AddAsync(zadatak);
          await _context.SaveChangesAsync();
          return createdZadatak.Entity;
       }
       public async Task<Zadatak> UpdateZadatak(Zadatak zadatak)
       {
          // Moram provjeriti najbolji način implementacije za update.
          ...
       }
       public async Task DeleteZadatak(int id)
       {
          await _context.Zadatci.Where(x => x.Id == id).ExecuteDeleteAsync();
       }
 }
```

## Korištenje novih repozitorija ili servisa u drugim servisima i kontrolerima

 - Ovo je samo registracija dependencya, nakon ovoga se repozitorij/servis mora predati u konstruktor klase u kojoj ga želimo koristi, ovo je pokazano na primjeru izrade servisa koji koristi naš ZadatciRepository u idućim točkama.
 - Kako bi omogućili korištenje novog repozitorija/servisa u drugim klasama, moramo ga registrirati u datoteku "TeachABit.API/Configurations/DependencyRegistraion.cs" na sljedeći način:

```c#
   services.AddScoped<IZadatciRepository, ZadatciRepository>();
```

## Mapping sa AutoMapper-om

 - Automapper koristimo za prijelaz iz modela u DTO i obratno.

Primjer dodavanje postavke mapiranja za Zadatak -> ZadatakDto i obratno (Datoteka TeachABit.Model/Mapping/AutoMapperProfile)

```c#
    // Ovime se mapiraju sva polja koja postoje u obe klase!, za naš primjer to je samo polje Naziv.
    CreateMap<Zadatak, ZadatakDto>().ReverseMap();
```

  - Kako bi koristili AutoMapper u nekom servisu predajemo ga preko konstruktora.

```c#
   public class ZadatciService (IMapper mapper) : IZadatciService
   {
       private readonly IMapper _mapper = mapper;
   }
```
  - Primjer korištenja

```c#
   // varijabla zadatak je tipa Zadatak, ovo mapiranje je iz Zadatak u ZadatakDto.
   ZadatakDto zadatakDto = _mapper.Map<ZadatakDto>(zadatak)
```

## Service layer
 - Unutar foldera "TeachABit.Service/Services/{DomenaServisa}" napraviti klasu {DomenaServisa}Service.cs. (npr. ZadatciService).
 - Unutar istog foldera napraviti interface I{DomenaServisa}Service.cs (npr. IZadatciService) kojeg će servis implementirati.
 - {DomenaServisa} ima istu ulogu kao kod modela, ali je u **množini**. (ne mora nužno biti ista).

Primjer za ZadatciService.cs i IZadatciService:
 - IZadatciService.cs
    - svaka metoda koja poziva neku asinkronu metodu repozitorija mora biti asinkrona
    - svaka metoda service sloja vraća tip ServiceResult ili ServiceResult<T> gdje je T neki DTO, lista DTO-a ili slično
    - metode service sloja **uvijek** rade s DTO klasama, a **nikad** s modelima.
    - zbog toga tip uvijek mora biti Task<ServiceResult<TipPodatkaKojiVraća>> ili Task<ServiceResult> ako metoda ne vraća podatke (bez Task ako ne poziva asinkrone metode).
```c#
 public interface IZadatciService
 {
     Task<ServiceResult<List<ZadatakDto>>> GetZadatakList();
     Task<ServiceResult<ZadatakDto>> GetZadatak(int id);
     Task<ServiceResult<ZadatakDto>> CreateZadatak(ZadatakDto zadatak);
     Task<ServiceResult<ZadatakDto>> UpdateZadatak(ZadatakDto zadatak);
     Task<ServiceResult> DeleteZadatak(int id);
 }
```
 - ZadatciService.cs
    - svaki servis mora kroz konstruktor stvoriti polje _{domenaRepozitorija}Repository kako bi imao pristup repozitoriju na sljedeći način:
```c#
 public class ZadatciService(IZadatciRepository zadatciRepository, IMapper mapper) : IZadatciService
 {
       private readonly IZadatciRepository _zadatciRepository = zadatciRepository;
       private readonly IMapper _mapper = mapper;

       public async Task<ServiceResult<List<ZadatakDto>>> GetZadatakList()
       {
          List<ZadatakDto> zadatci = _mapper.Map<List<ZadatakDto>>(await _zadatciRepository.GetZadatakList());
          return ServiceResult<List<ZadatakDto>>.Success(zadatci);
       }
       public async Task<ServiceResult<ZadatakDto>> GeZadatak(int id)
       {
          ZadatakDto? zadatak = _mapper.Map<ZadatakDto>(await _zadatciRepository.GetZadatak(id));
          // Ovaj MessageDescriber još nije dodan u codebase
          if(zadatak == null) return ServiceResult<ZadatakDto>.Failure(MessageDescriber.ItemNotFound());
          return ServiceResult<ZadatakDto>.Success(zadatak);
       }
       public async Task<ServiceResult<ZadatakDto>> CreateZadatak(ZadatakDto zadatak)
       {
          ZadatakDto createdZadatak = _mapper.Map<ZadatakDto>(await _zadatciRepository.CreateZadatak(_mapper.Map<Zadatak>(zadatak)));
          return ServiceResult<ZadatakDto>.Success(createdZadatak);
       }
       public async Task<ServiceResult<ZadatakDto>> UpdateZadatak(ZadatakDto zadatak)
       {
          // Moram provjeriti najbolji način implementacije za update.
          ...
       }
       public async Task<ServiceResult> DeleteZadatak(int id)
       {
          await _zadatciRepository.DeleteZadatak(id);
          return ServiceResult.Success();
       }
 }
```

## Controller layer
 - Unutar foldera "TeachABit.Service/Controllers" napraviti klasu {DomenaKontrolera}Controller.cs. (npr. ZadatciController.cs).
 - {DomenaKontrolera} ima istu ulogu kao kod modela, ali je u **množini**. (ne mora nužno biti ista, ali trebala bi pratiti imena domena servisa tako da su kontroleri i servisi vezani 1-1).
 - Uloga kontrolera je samo da poziva servis, on ne smije imati nikakvu takozvanu "poslovnu logiku".
 - Svaki kontroler mora nasljeđivati BaseController
 - Svaka metoda kontrolera vraća Task<IActionService> ili samo IActionService ako ne poziva asinkrone metode
 - Vraćanje service resulta se obavlja sa metodom ControllerResult()

Primjer za ZadatciController.cs:

```c#
[ApiController]
[Route("api/[controller]")]
public class ZadatciController(IZadatciService zadatciService) : BaseController
{
    private readonly IZadatciService _zadatciService = zadatciService;

    [HttpGet]
    public async Task<IActionResult> GetZadatakList()
    {
        return GetControllerResult(await _zadatciService.GetZadatakList());
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetZadatak(int id)
    {
        return GetControllerResult(await _zadatciService.GetZadatak(id));
    }

    [HttpPost]
    public async Task<IActionResult> CreateZadatak(ZadatakDto zadatak)
    {
        return GetControllerResult(await _zadatciService.CreateZadatak(zadatak));
    }

    [HttpPut]
    public async Task<IActionResult> UpdateZadatak(ZadatakDto zadatak)
    {
        return GetControllerResult(await _zadatciService.UpdateZadatak(zadatak));
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> DeleteZadatak(int id)
    {
        return GetControllerResult(await _zadatciService.DeleteZadatak(id));
    }
}
```

