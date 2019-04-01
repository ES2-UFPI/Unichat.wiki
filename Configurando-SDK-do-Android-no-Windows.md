## Configurando SDK do Android no Windows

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