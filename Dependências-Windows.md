## Instalando Chocolatey
Para instalar as libs no Windows, vamos utilizar um Package Manager chamado Chocolatey. Execute o prompt de comando como administrador utilizando a tecla “Windows + X” ou clicando com o botão direito sobre o botão “Iniciar”:

![](https://i.ibb.co/L0bnfwp/menu-Windows.jpg)

Agora, copie o código abaixo em sua linha de comando de acordo com o prompt que estiver utilizando:

**CMD**

```sh
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```

**PowerShell**

Antes de executar o comando de instalação, precisamos verificar se você está habilitado para instalar bibliotecas no PowerShell. Dentro do seu terminal, execute o seguinte comando:
```sh
Get-ExecutionPolicy
```
Se o retorno desse comando for “Restricted”, execute o próximo comando em seu terminal, se não, prossiga para o próximo passo:
```sh
Set-ExecutionPolicy AllSigned
```

Agora, com a devida permissão, execute o próximo comando:
```sh
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```
Agora, teste se a instalação ocorreu corretamente executando o seguinte comando no seu terminal:
```sh
choco
```

Com o Chocolatey instalado, vamos instalar o Node, Python2 e a JDK8 (Java Development Kit 8):

```sh
choco install -y nodejs.install python2 jdk8
```

_Caso já possua o Node e o JDK instalados, certifique-se que a versão do Node é superior a 4 e que a versão do JDK é superior a 8._

Com o NodeJS instalado, vamos instalar o CLI (Command Line Interface) do React Native:
```sh
npm install -g react-native-cli
```
Se você obter um erro **Cannot find module ‘npmlog’**, execute o comando
```sh
curl -0 -L https://npmjs.org/install.sh | sudo sh
```
Se tudo ocorreu bem até aqui, você conseguirá executar o seguinte comando:
```sh
react-native -h
```


