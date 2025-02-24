**Instalação**

<< [VOLTAR PARA TELA INICIAL](https://github.com/Wanderson304/Script-Hercules-AD) <br>

================================================================================

Para usar o Hércules garanta que seu servidor ou computador atende aos requisitos abaixo:

> [!IMPORTANT]
> - Microsoft Excel 2016 ou Superior | com recurso de Power Query <br>
> - Excel com macros habilitada   <br>
> - PowerShell V.5 ou Superior <br>
> - Windows 10 Pro ou Superior com RSAT instalado <br>
> - Computador ingressado no domínio que deseja exportar o relatórios <br>
> - Um Usuário com permissão de leitura no Active Directory <br>

Olá, você tem duas opções para configurar o Zeus 365 <br>

#### Opção 01

ASSISTA O VÍDEO DE INSTALAÇÃO AQUI:

[CLIQUE AQUI](https://www.youtube.com/watch?v=H29OyZECxWw&list=PL6X1uOqoBPc0Um6L5r65NFr4sQ2YkvoNH&index=2) <br>

#### Opção 02 <br>

SIGA O PASSO A PASSO ABAIXO:

#### Passo 1:  <br>
Verifique se seu computador está usando o PowerShell V.5 ou versão superior<br>

Caso SIM - AVANCE PARA O PASSO 2  <br>
Caso NÃO - CLIQUE [AQUI](https://learn.microsoft.com/pt-br/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.5) para baixar o PowerShell V.7 e faça a instalação.

#### Passo 2:  <br>
Verifique se Excel que você está usando é o 2016 ou posterior  <br>
somente a partir da versão 2016 é possível usar o Power Query<br>

Caso SIM - AVANCE PARA O PASSO 4 <br>
Caso NÃO - NÃO PROSSIGA COM A INSTALAÇÃO

[[Parei o tutorial aqui]]

#### Passo 3: <br>

Realizar configuração do Hércules AD

Baixe a pasta zipada Script-Zeus [AQUI](https://github.com/Wanderson304/Script-Zeus-365/blob/main/Script-Zeus.rar) <br>
Botão de Download fica na direita superior da janela <br>

![image](https://github.com/user-attachments/assets/bd7e60d6-587a-49d0-90a9-62b5c8281441)


> [!IMPORTANT]
> - Você deve baixar apenas a pasta **Script-Zeus** em seguida extrair<br>
> - A pasta **Script-Zeus** deve ser única. Deve existir uma única pasta com esse nome dentro da unidade C://<br>

Após baixar a pasta zipada **Script-Zeus** Extraia para o mesmo nome  <br>

[[ATENÇÃO:]] 
Dentro da pasta **Script-Zeus** não pode ter outra pasta **Script-Zeus**

![image](https://github.com/user-attachments/assets/9c7c10b3-9364-4c4e-9c69-fbd73359dc8d)

Agora jogue a pasta **Script-Zeus** para dentro da unidade C:\ do seu Sistema


![image](https://github.com/user-attachments/assets/02aebcf6-b4ea-492e-9bd3-112162e03531)

#### Passo 5 <br>

Adicionar o caminho **C:\Script-Zeus** na lista confiável do Excel

[CLIQUE AQUI PARA VER O PASSO A PASSO](https://github.com/Wanderson304/Script-Zeus-365/issues/5) <br>

#### Passo 6 <br>

Abra o aplicativo PowerShell com permissão de administrador <br>

![image](https://github.com/user-attachments/assets/4e4ccf9a-45f7-45bd-91fe-d8cabc94d75b)

Digite o seguinte comando, em seguida aperte Enter

```
cd C:\Script-Zeus 

```
Para iniciar a configuração basta digitar o comando abaixo, em seguida aperte Enter

```
.\Start.ps1 

```

Durante a configuração você vai precisar confirmar algumas perguntas.
digite [[A]] ou [[a]] para aceitar cada pergunta.

### Passo 7: <br>

Iniciando o Script-Zeus. Após a instalação/configuração a tela inicial será aberta <br>

![image](https://github.com/user-attachments/assets/562b3c2d-ada1-42d0-a28b-9356ff6e3b74)


Mas caso não abra automaticamente basta acessar a pasta **C:\Script-Zeus\App** e executar o arquivo **Home.sp1**, <br>
clique com o botão direito encima do arquivo e depois na opção **Executar com o PowerShell**

O arquivo **Home.ps1** fica localizado no caminho C:\Script-Zeus\App, porém para facilitar <br>
você pode criar um atalho na área de trabalho. <br>

![image](https://github.com/user-attachments/assets/4adaf5b3-effe-489d-b513-5ff6fea32521)

Pronto agora é aproveitar ⚡️🔱⚡️ 🏛️ ⚡️🔱⚡️ !!!

Caso enfrente problemas durante a instalação ou o uso do Script Zeus acesse o fórum de ajuda:

[CLIQUE AQUI PARA ABRIR O Fórum DE AJUDA](https://github.com/Wanderson304/Script-Zeus-365/issues) <br>

<< [VOLTAR PARA TELA INICIAL](https://github.com/Wanderson304/Script-Zeus-365) <br>