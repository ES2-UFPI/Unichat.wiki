# Instalando Dependências
***

## Instalando NodeJs
***

Precisamos utilizar o node para poder utilizar seu gerenciador de pacotes para instalar a CLI do react native posteriormente.

Para isso entre no [site](https://nodejs.org/en/download/) do nodejs baixe o arquivo e instale.

## Instalando React Native Cli
***

Com o nodejs instalado podemos usar o [npm](https://github.com/ES2-UFPI/Unichat/wiki/Dependências-Linux) agora para instalar a CLI do react native:

```sh
npm install -g react-native-cli
``` 

Você pode utilizar o [yarn](https://yarnpkg.com/pt-BR/) também para fazer a instalação fica a seu critério.

```sh
yarn add -g react-native-cli
```

## Instalando o JDK(Java Development Kit)
***

Agora precisamos instalar a versão 8 (ou posterior) da JDK, use o seguinte comando:

```sh
sudo add-apt-repository ppa:openjdk-r/ppa
sudo apt-get update
sudo apt-get install openjdk-8-jdk
```

Verifique se foi instalado corretamente

```sh
java -version
```
# Configurando SDK do Android

Crie a pasta onde será instalado o SDK.

```sh
mkdir ~/Android/Sdk
```
Acesse https://developer.android.com/studio/#downloads, na opção "Command line tools only" baixe a SDK referente ao seu sistema.

Feito o download extraia o conteúdo para a pasta criada anteriormente.

Agora precisamos configurar algumas variáveis de ambiente, primeiro procure por um dos seguintes arquivos no seu sistema `~/.bash_profile`, `~/.profile` ou `~/.zshrc` abra-o e adicione as seguintes linhas.
```sh
export ANDROID_HOME=~/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/platform-tools
```
lembrando que esse caminho é para a pasta `~/Android/Sdk` se estiver utilizando uma diferente altere no arquivo.

Agora no terminal execute o seguinte comando:
```sh
~/Android/Sdk/tools/bin/sdkmanager  "platform-tools" "platforms;android-27" "build-tools;27.0.3" 
```
Aceite todas as licenças digitando `y` caso necessário.