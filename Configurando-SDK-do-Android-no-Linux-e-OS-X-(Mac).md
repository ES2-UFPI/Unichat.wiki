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