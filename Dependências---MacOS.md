Para configurar o ambiente Android no MacOS, vamos precisar instalar 3 dependências: Node, Watchman, JDK. Boa parte desses pacotes podemos utilizar o Homebrew para sua instalação. Caso deseje saber mais um pouco sobre os três pacotes citados acima, deixarei links específicos para suas páginas abaixo:

[Homebrew](https://brew.sh/index_pt-br)
[Watchman](https://facebook.github.io/watchman/)
[JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

## Instalando Homebrew
O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Instalando Node e Watchman
Com o Homebrew instalado, vamos instalar o NodeJS e o Watchman:

```sh
brew update
brew install node
brew install watchman
```

## Instalando React Native CLI
Com o NodeJS instalado podemos seguir para a instalação da CLI (Command Line Interface) do React Native:

```sh
npm install -g react-native-cli
```
Ou se utiliza o yarn, pode fazer também:
```
yarn global add react-native-cli
```

## Instalando JDK (Java Development Kit)
O último item a ser instalado é o JDK (Java Development Kit) do Java que pode ser baixado pelo link (Após instalado, execute o .dmg e instale seguindo os passos do instalador): [JDK 12](https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html)
