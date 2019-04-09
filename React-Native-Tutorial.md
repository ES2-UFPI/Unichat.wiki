# Introdução

[React Native](https://facebook.github.io/react-native/) é um framework javascript desenvolvido pelo facebook para construção de apps mobiles nativos. Ele faz uso do framework [React](https://reactjs.org) e oferece uma grande quantidade de componentes e API's.

# Todo App
Neste turorial iremos fazer um app simples para registro e visualizações de tarefas, utilizando dos recursos disponibilizados pelo React Native e com o serviço [Cloud Firestore](https://firebase.google.com/docs/firestore/?hl=pt-br).

Primeiro é necessário ter todo o ambiente configurado para poder construir o app. Siga o [tutorial](https://github.com/ES2-UFPI/Unichat/wiki) dessa wiki, para fazer a configuração do seu ambiente.

Para começar é necessário primeiro que você faça o clone do seguinte repositório: https://github.com/netochaves/TodoDemo neste repositório terá os arquivos iniciais para o projeto. Feito o clone do repositório, abra a pasta do projeto com um terminal e digite o seguinte comando:
```sh
npm install
```
Este comando irá instalar todos os modulos necessários para o projeto.

Agora abra o projeto com o seu editor ou IDE, crie um novo arquivo `Todos.js` na raiz do projeto, agora no arquivo `index.js` altere para que ele aponte para o novo arquivo criado

```js
import { AppRegistry } from "react-native"
import Todos from "./Todos"
import { name as appName } from "./app.json"

AppRegistry.registerComponent(appName, () => Todos)
```
Aqui estou importando o arquivo Todos, e colocando para que ele seja mostrado quando o app inicializar.

Agora configure uma classe js basica no `Todos.js` 

```js
import React from 'react';
class Todos extends React.Component {
  render() {
    return null;
  }
}
export default Todos;
```
`render()` é o método que renderiza a tela cada vez que seu estado muda, por enquanto não estamos renderizando nada.

## Criando a estrutura do Cloud Firestore
O cloud firestore permite que documentos (Objetos de data) sejam registrados em coleções. Nosso Todo App vai ter apenas uma lista de todos, esses todos serão armazenados em uma coleção de "todos" no firestore. Cada documento representa um todo e terá os seus dados, no nosso caso apenas o titulo e o status ("complete").

O primeiro passo é criar uma referência para a coleção, que pode ser usado dentro do nosso componente para enviar requisições e receber respostas. Vamos importar o `react-native-firebase` e criar essa referência no construtor do componente.

```js
import React from 'react';
import firebase from 'react-native-firebase';
class Todos extends React.Component {
  constructor() {
    super();
    this.ref = firebase.firestore().collection('todos');
  }
...
```
## Criando a UI

Para não longar muito esse tutorial iremos utilizar _styles in-line_ mas você deve utilizar [_StyleSheet_](https://facebook.github.io/react-native/docs/stylesheet.html) para os seus aplicativos. 

A UI vai ser simples: uma scrollabe list de todos e um textInput com um Button para adicionar novos todos. Vamos adicionar nossa UI ao método `render()`

```js
render() {
  return (
    <View>
      <ScrollView>
        <Text>List of TODOs</Text>
      </ScrollView>
      <TextInput
        placeholder={'Add TODO'}
      />
      <Button
        title={'Add TODO'}
        disabled={true}
        onPress={() => {}}
      />
    </View>
  );
}
```
É necessário que se faça os imports dos componentes utilizados na UI, portanto nas primeiras linhas do arquivo, adicione:
```js
import { ScrollView, View, Text, TextInput, Button } from 'react-native'
```
Com isso rode o comando `react-native run-android` e você deverá ver uma tela como a seguinte:

![](https://user-images.githubusercontent.com/19830660/55833821-d1cb7900-5aee-11e9-960c-71a53541ff23.png)

Agora precisamos pegar o texto digitado no textInput para que possamos enviar o valor para o cloud Firestore quando o botão for pressionado.

Adicione o state para o construtor:

```js
constructor() {
    super();
    this.ref = firebase.firestore().collection('todos');
    this.state = {
        textInput: '',
    };
}
```


