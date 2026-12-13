# LocalDeliveryLab

Saját DevOps portfólióprojekt. Egy .NET-es Sudoku-alkalmazáson mutatom be, hogyan jut el egy kódmódosítás a helyi Git-repóból a tesztelt, kézzel jóváhagyott kiadásig. A labor Windows alatt, WSL-ben és Docker-konténerekkel fut.

## A kiadás menete

Egy Gitea-push automatikusan elindítja a Jenkins-pipeline-t. A Jenkins lefordítja az alkalmazást, lefuttatja a teszteket, előállítja és ellenőrzi a build eredményét, majd kézi jóváhagyásra vár. Az ntfy asztali értesítést küld, a Mailpit pedig helyi tesztlevelet fogad. Mindkét üzenet ugyanahhoz a Jenkins-futáshoz vezet, ahol a kiadásról dönteni lehet.

## Ellenőrzött eredmények

| Próba | Eredmény |
| --- | --- |
| Jóváhagyott kiadás (#16) | A Jenkins a kézi jóváhagyás után publikálta a ZIP-csomagot és a hozzá tartozó SHA-256 ellenőrzőösszeget. |
| Megszakított kiadás (#17) | Az Abort után a publikálási szakasz kimaradt, és a kiadási mappában nem jelent meg új csomag. |
| Kétcsatornás értesítés | Egy push után az ntfy értesítéséből és a Mailpit leveléből is megnyitottam ugyanazt a Jenkins-futást, majd megszakítottam a kiadást. |

![A Sudoku-CI #16-os futása a Jenkinsben. Az Approve release naplója rögzíti a kézi jóváhagyást, a Publish release szakasz sikeres.](docs/jenkins-run-16.png)

## Egy hibakeresési eset

Egy második Gitea-példány indítása után a Jenkins SSH-hostkulcs-eltérést jelzett. A Docker-hálózat ellenőrzésekor kiderült, hogy a két példány ugyanazon a hálózaton azonos néven volt elérhető. A tesztpéldány leválasztása után újrafuttattam a pipeline-t, és a checkout ismét sikerült.

A tervezéshez és a hibakereséshez AI-t is használtam. A javaslatokat a saját környezetemben ellenőriztem a Jenkins naplója és a kiadási mappa tartalma alapján.

## Következő lépés

Ansible-lel szeretném automatizálni a labor felépítését. A próba akkor sikeres, ha egy frissen előkészített környezetben egy `git push` elindítja a Jenkins-futást, és a pipeline eljut a jóváhagyási pontig.

## Új mérföldkő: automatizált kiépítés és ellenőrzött kiadás

A helyi Gitea–Jenkins CI/CD labor kiépítése Ansible-lel automatizált.
A teljes folyamatot külön, üres szolgáltatásadatokból induló
környezetben is ellenőriztem.

### Automatikus CI

A Gitea-commit automatikusan elindítja a Sudoku-pipeline-t:
.NET-build, 4 unit teszt, artifactkészítés és 4 artifactteszt.

![Commitból tesztelt artifact](docs/sudoku-automated-ci.webp)

### Kézi jóváhagyáshoz kötött kiadás

Jóváhagyás után ZIP-csomag és SHA-256 ellenőrzőösszeg készül.
Az ellenőrzőösszeg vizsgálata sikeres; elutasítás esetén
nem keletkezik új kiadás.

![Jóváhagyott és elutasított kiadás](docs/sudoku-release-approval-abort.webp)

### Idempotens újrafuttatás

A teljes kiépítés ismételt futtatása:
105 sikeres task, 0 változás, 0 hiba.

![Az Ansible-kiépítés változtatásmentes újrafuttatása](docs/ansible-idempotent-rerun.png)

Külön automatizált állapotellenőrzés és commit–checkout működési
próba is készült. A bemutatóképek válogatott konzolrészleteket
tartalmaznak; a megvalósítás forrásai privát repókban maradnak.
