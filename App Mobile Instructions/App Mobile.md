
## Instalando as ferramentas necessárias

### Yalc

Ele é uma ferramenta que atua como um repositório local de pacotes.

Instalação utilizando NPM:

```
npm i yalc -g
```

Instalação utilizando Yarn:

```
yarn global add yalc
```

Como utilizar:

Antes de tudo, é necessário gerar uma build funcional para ser publicada e funcionar corretamente, após feito isso, basta publicar o pacote com o comando a seguir:

```
yalc publish
```

Para adicionar o pacote publicado em um projeto, dentro deste projeto basta executar o seguinte comando que funciona como o `yarn add`:

```
yalc add <nome_do_pacote>
```

### Android Studio

#### Ambiente WSL 

Instalar o Android Studio e o Android SDK para compilação do projeto:

```
sudo snap install android-studio --classic
```

Para executar o Android Studio basta rodar o comando:

```
sudo snap run android-studio
```

##### Adicione a PATH ANDROID_HOME no WSL

Para a aplicação conseguir gerar a build do aplicativo ela irá precisar do Android SDK, para isso precisamos definir a variável de ambiente `ANDROID_HOME` dentro do WSL para apontar pro Android SDK presente no Windows, para isso, adicione as seguintes linhas no arquivo `~/.bashrc` ou `~/.zshrc`:

```
export ANDROID_HOME=/home/<username>/Android/Sdk
```

Após serem feitas as modificações, salve o arquivo e execute o comando a seguir para aplicar a nova variável:

```
source ~/.bashrc

# ou

source ~/.zshrc
```

##### Instalando  o Java Development Kit (JDK)

Obtenha uma versão compatível com o projeto, que nesse caso é a 17.

```
sudo apt install openjdk-17-jdk
```

E em seguida adicione as seguintes linhas no arquivo `~/.bashrc` ou `~/.zshrc`:

```
export JAVA_HOME=/usr/lib/jvm/java-<version_number>-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

Após serem feitas as modificações, salve o arquivo e execute o comando a seguir para aplicar a nova variável:

```
source ~/.bashrc

# ou

source ~/.zshrc
```

#### Ambiente Windows

Baixar e instalar a versão mais recente do Android Studio: [https://developer.android.com/studio?hl=pt-br](https://developer.android.com/studio?hl=pt-br)

### Permitir WSL visualizar dispositivos conectados nas portas USB

Para permitir que o WSL veja dispositivos USB, instale o utilitário `usbipd-win` no Windows (Necessário credenciais de Admin):

```
winget install usbipd-win
```

Execute o seguinte comando para listar todos os dispositivos USB conectados:

```
usbipd list
```

Irá ver algo como:

```
BUSID  VID:PID    DEVICE                                                        STATE
2-1    046d:c077  Dispositivo de Entrada USB                                    Not shared
2-2    22b8:2e82  motorola edge 50 fusion                                       Not shared
```

Vincule o dispositivo USB ao WSL, execute o comando a seguir, substituindo `<busid>` pelo ID do barramento que você desejar (Necessário credenciais de Admin somente uma vez por barramento):

```
usbipd bind --busid <busid>
```

Execute o comando para anexar o dispositivo ao WSL:

```
usbipd attach --busid <busid> --wsl
```
Obs: Após anexado, se listar novamente com o comando `usbipd list`, o dispositivo deverá estar com o `STATE` como `Attached`.

Quando terminar de usar o dispositivo, execute o seguinte comando no PowerShell para desanexá-lo:

```
usbipd detach --busid <busid> --wsl
```
Obs: Após desanexado, se listar novamente com o comando `usbipd list`, deverá estar com o `STATE` como `Shared`.

Para visualizar os dispositivos conectados no WSL, basta instalar o pacote `usbutils` no Linux para utilizar o comando `lsusb` para visualizá-los:

```
sudo apt install usbutils
```

### Android Debug Bridge (ADB) no WSL

Instalar os pacotes `adb` e `fastboot`:

```
sudo apt install adb fastboot
```

Após instalado, deverá ser possível listar os dispositivos conectados através do seguinte comando:

```
adb devices
```
Obs: Caso tenha anexado com sucesso algum dispositivo utilizando o `usbipd`, ele deverá aparecer na listagem.

### Preparando os projetos

#### Projeto: grafeno-app-components

Instale as bibliotecas necessárias, e utilizando o `yalc` publique elas localmente:

```
yarn install

yarn build

yalc publish
```

#### Projeto: grafeno-sa-banking-app-sdk-seguranca

Instale as bibliotecas necessárias, e utilizando o `yalc` publique elas localmente:

```
yarn install

yarn build

yalc publish
```

#### Projeto: banking-app-core

Crie um novo token de acesso no Github: [https://github.com/settings/tokens](https://github.com/settings/tokens)

Tipo de token: `classic`
Permissões: `repo` e `read:packages`

No projeto, garantir a variável de ambiente `YARN_NPM_AUTH_TOKEN` onde o valor é o seu token gerado (ex: `ghp_XXXXXXX`).
Exemplo: 

```
YARN_NPM_AUTH_TOKEN=ghp_XXXXXXX
```

Preparando o ambiente:

Antes de tudo, adicione os pacotes que foram publicados localmente com o `yalc`:

```
yalc add @grafeno-sa/grafeno-app-components@1.0.31

yalc add @grafeno-sa/grafeno-sa-banking-app-sdk-security@1.0.9
```

Caso tudo seja feito corretamente, você verá as seguintes dependências adicionadas ao arquivo `package.json`:

```
{
  ...
  "dependencies": {
    ...
    "@grafeno-sa/grafeno-app-components": "file:.yalc/@grafeno-sa/grafeno-app-components",
    "@grafeno-sa/grafeno-sa-banking-app-sdk-security": "file:.yalc/@grafeno-sa/grafeno-sa-banking-app-sdk-security",
    ...
  }
  ...
}
```

Após feito isso, basta instalar as dependências com o comando abaixo:

```
yarn install
```

Por último, para não haver problemas, adicione a seguinte variável de ambiente no arquivo `.env.development`:

```
ROLLBAR_TOKEN=''
```
## Rodando a aplicação

### Validação (Opcional) (Recomendado)

Para validar que tudo que precisamos está funcionando como deve, é necessário executar o seguinte comando:

```
npx react-native doctor
```
Obs: Esse comando serve para ajudar a diagnosticar erros e corrigir erros dentro do ambiente de desenvolvimento de uma aplicação React Native. 
Para saber mais acesse: [Meet Doctor, a new React Native command](https://reactnative.dev/blog/2019/11/18/react-native-doctor)

Ele deverá retornar algo como isso:

```
Common
 ✓ Node.js - Required to execute JavaScript code
 ✓ yarn - Required to install NPM dependencies
 ● Metro - Metro Bundler is not running

Android
 ✖ Adb - No devices and/or emulators connected. Please create emulator with Android Studio or connect Android device.
 ✓ JDK - Required to compile Java code
 ✖ Android Studio - Required for building and installing your app on Android
 ✓ ANDROID_HOME - Environment variable that points to your Android SDK installation
 ✓ Gradlew - Build tool required for Android builds
 ✓ Android SDK - Required for building and installing your app on Android

Errors:   2
Warnings: 1

Usage
 › Press f to try to fix issues.
 › Press e to try to fix errors.
 › Press w to try to fix warnings.
 › Press Enter to exit.
```
Obs: No cenário acima, após conectar um dispositivo ou emulador, já é possível realizar a instalação do aplicativo no dispositivo reconhecido pelo `adb`.

### Instalando o aplicativo

#### Android

Com tudo configurado, para iniciar a instalação do aplicativo , execute o seguinte comando e aguarde até os processos serem finalizados:

```
yarn android:development
```

Caso tudo ocorra bem, já é possível abrir o aplicativo que foi instalado em seu dispositivo. 
Com ele aberto, podemos executar o comando `yarn start` para que as ferramentas de debug estejam disponíveis para darmos continuidade ao desenvolvimento, iremos obter o seguinte output:

![[Pasted image 20250924180114.png]]

