# Debian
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
