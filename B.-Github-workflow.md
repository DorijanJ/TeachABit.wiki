Workflow za git/github

1. Otvaranje/dobivanje issuea za specificni task.
2. Kada dobijete issue, ako već ne postoji grana za njega otvorite novu granu klikom na "Create a branch for this issue" unutar stranice tog issuea. Neka ime grana bude default ime koje github nudi.
3. Runati "git pull" ili "git fetch" lokalno dok ste u dev grani.
4. Runati "git checkout {ime_grane}" gdje je {ime_grane} ime grane koju ste napravili.
5. Kada ste na toj grani možete krenuti raditi.
6. Kada nešto napravite runnajte "git add .", zatim "git commit -m {commit_message}" gdje je {commit_message} poruka koja objašnjava što je taj commit napravio. Neka taj commit message zapocinje velikim slovom i bude jedna rečenica bez točke na kraju, koja opisuje pitanje "što je ovaj commit napravio ili dodao". npr. "Backend google autentikacija" ili "Popravio grešku pri dohvatu korisnika, dodao autorizaciju". Ovo se također može odraditi unutar visual studio code pomoću njihovog izbornika gdje ne morate pisati git add. nego samo dodati commit message i stisnuti commit.
7. Nakon n commitova, runati "git push" ili "git push --set-upstream remote {ime_grane}" ako grana ne postoji na githubu.
8. U github interfaceu unutar browsera stvoriti pull request iz vaše grane u dev granu.
9. Ako za pull request piše da postoje merge conflicts, otići u visual studio code (može i samo terminal ali meni je ovdje najlakše) i u terminal napisati "git pull origin dev", nakon toga će visual studio code prikazati merge conflicte koje možete riješiti i pushati u novom commitu.
10. Taj pull request se nakon reviewa mergea u dev granu i svi ga mogu vidjeti kada pullaju dev.