# Instalando Dependências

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
# Configurando SDK do Android no Windows

Crie uma pasta em um local desejado para instalação da SDK. Ex: `C:\Android\Sdk`.

Anote esse caminho para ser utilizado posteriormente

Acesse esse [link](https://developer.android.com/studio/#downloads), e desça a página até chegar na seguinte seção selecionando logo após o download par Windows:

![](https://i.ibb.co/c6kPKNp/Captura-de-Tela-selecionar-rea-20190401175541.png)

Após feito o Download, extraia o conteúdo do pacote para a pasta criada no passo anterior.

Agora, no Painel de Controle do Windows, abra o item **Sistema e Segurança** ou **Sistema**, clique em **Configurações avançadas do sistema**, selecione **Variáveis de ambiente** e clique no botão **Nova variável de ambiente**, indique o nome da variável como **ANDROID_HOME**, adicione o caminho utilizado acima (Ex: C:\Android\Sdk) como segundo parâmetro e clique em OK.

![](https://github.com/Rocketseat/ambiente-react-native/blob/master/assets/5.png)

Na mesma janela de **Variáveis de ambiente** no Windows, clique na variável **PATH** e então em **Editar**. Haverá uma lista de caminhos e você deve adicionar esses dois novos caminhos no fim da lista:

Primeiro
```sh
%ANDROID_HOME%\platform-tools
```

Segundo
```sh
%ANDROID_HOME%\tools
```

**OBS: Se sua versão do Windows for menor que a 10 sempre coloque ponto-e-virgula ";" no final dos caminhos para eles não se juntarem**

Agora, abra seu Command Prompt ou PowerShell como administrador e execute o seguinte comando:
```sh
C:\Android\Sdk\tools\bin\sdkmanager  "platform-tools" "platforms;android-27" "build-tools;27.0.3" 
```
**Aceite todas licenças digitando `y` quando necessário.**

E gg :)

