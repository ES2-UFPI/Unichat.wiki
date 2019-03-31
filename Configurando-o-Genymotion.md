Genymotion é um emulador android muito utilizado por desenvolvedores de app, é mais leve e mais rapido.

## VirtualBox

Para utilizar do Genymotion é necessário possuir o VirtualBox na maquina, em ambiente linux (Debian-base) utiliza o seguinte comando:

```sh
sudo apt-get intall virtualbox
```

Em ambientes windows ou Mac OS apenas entre no site de download https://www.virtualbox.org/wiki/Downloads e baixe a versão referente ao seu sistema.

## Genymotion
Agora podemos baixar o genymotion, entre no site de download da versão gratuita do genymotion https://www.genymotion.com/fun-zone/ clique no botão "Download Genymotion Personal Edition". Será necessário a criação de uma conta para continuar com o download, crie a conta e o arquivo será baixado.

Em ambientes Windows e Mac OS basta executar o arquivo para instalar.

Caso esteja em ambientes linux será necessário alguns passsos, primeiro navegue até a pasta onde o arquivo baixado está, e execute o seguinte comando:

```sh
chmod +x genymotion-3.0.1-linux_x64.bin
./genymotion-3.0.1-linux_x64.bin
```
**Caso tenha baixado uma versão diferente do genymotion, altere o nome**

feito isso o genymotion estará instalado para inicar o programa, navegue até a pasta "/home/{user}/genymotion/ e execute o seguinte comando:
```sh
./genymotion
```

Caso não apareça nenhum erro você verá a seguinte tela:
![](https://user-images.githubusercontent.com/19830660/55296092-84af1f00-53eb-11e9-9b1d-a27c87c4f35e.png)

No canto superior esquerdo clique em Genymotion, depois em configurações, Você verá a seguinte tela:
![](https://user-images.githubusercontent.com/19830660/55296146-ee2f2d80-53eb-11e9-8516-59536674a2fb.png)

Faça login com sua conta do genymotion. Feito isso agora entre na aba ADB, para informarmos o caminho do SDK do Android.
Selecione a opção "Use custom Android SDK tools" e coloque o caminho do SDK Android que você definiu. (Ex.: C `C:\Android\Sdk` ou `~/Android/Sdk`) Como na imagem abaixo.
![](https://user-images.githubusercontent.com/19830660/55296401-4582cd00-53ef-11e9-985a-2058d587eb7e.png)

Agora feche a tela de configurações e volte para a tela inicial, você verá diversos templates de dispositivos, escolha o de sua preferência e clique nele.

https://user-images.githubusercontent.com/19830660/55296429-a4484680-53ef-11e9-9d21-9c61e9ae1857.png

Será pedido um nome para o emulador, preencha e clique em instalar. Aguarde o download das dependências, ao finalizar o processo de download você verá o emulador na lista de dispositivos instalados.

![](https://user-images.githubusercontent.com/19830660/55296444-fab58500-53ef-11e9-90ed-ac09094e913a.png)

Com dois cliques o emular será aberto, se algum erro ocorrer, abra o emulador com o virtualbox para ter mais detalhes do erro. Com o emulador aberto execute o comando abaixo para rodar seu projeto.
```sh
react-native run-android
```
