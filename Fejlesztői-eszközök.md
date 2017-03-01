#Java fejlesző környezet 
[Telepítsünk egy JDK-t](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Java run-time and development libraries, executables, etc…):

Töltsünk le egy fejlesztő környezetet, mi az [Eclipse](https://eclipse.org/downloads/packages/eclipse-ide-java-developers/neon2)-t ajánljuk:

Állítsuk be a gyorsbillentyűket, ezek bizonyos parancsokhoz vannak kötve!

Ctrl + Alt + B; Ctrl + Alt + G…

![Eclipse Workspace Preferences](https://github.com/kholman-bosch/UniDeb2017-1/blob/master/UniDebAutomatedCar/img/Preferences.png)

#GitHub hozzáférés
A repo itt található: https://github.com/kholman-bosch/UniDeb2017-1

Regisztráljunk az email címünkkel!

Küldjünk egy "committer" kérést az alábbiaknak megfelelően:

`To: krisztian.holman@hu.bosch.com`

`Subject: [UniDeb] Committer`

`Content: <<your GitHub user name>>`
#Git source control install
Telepítsük a [Git](https://github.com/git-for-windows/git/releases/download/v2.11.0.windows.1/Git-2.11.0-64-bit.exe)-et a PC-nkre (portable verzió elérhető):

Hozzunk létre egy könyvtárat a fájlrendszeren a reponak

`git init`

Proxy beállítások (opcionális)

`git config --global http.proxy http://<<ProxyUserID>>:<<Pass>>@<<proxy>>:<<port>>`

Távoli repo csatolása

`git remote add unideb https://github.com/kholman-bosch/UniDeb2017-1`

Húzzuk le a távoli repo-t:

`git pull unideb master`

A lehúzott repo a fájlrendszeren:

![Git repo on filesystem](https://github.com/kholman-bosch/UniDeb2017-1/blob/master/UniDebAutomatedCar/img/LocalRepo.png)

User ID elmentése a repo-hoz

`git config --global user.name "Your Name"`

#Importáljuk Eclipse-be a projektet
![Project import](https://github.com/kholman-bosch/UniDeb2017-1/blob/master/UniDebAutomatedCar/img/ProjectImport.png)

#Verzió követés Eclipse-ből
![Git Eclipse GUI](https://github.com/kholman-bosch/UniDeb2017-1/blob/master/UniDebAutomatedCar/img/GitEclipseGui.png)