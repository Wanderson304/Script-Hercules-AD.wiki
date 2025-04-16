<< [VOLTAR PARA TELA INICIAL](https://github.com/Wanderson304/Script-Hercules-AD) <br>

**Instalação**

================================================================================

Para usar o Hércules garanta que seu servidor ou computador atende aos requisitos abaixo:

> [!IMPORTANT]
> - Microsoft Excel 2016 ou Superior | com recurso de Power Query <br>
> - Excel com macros habilitada   <br>
> - PowerShell V.5 ou Superior <br>
> - Windows 10 ou Superior com RSAT instalado <br>
> - Computador ingressado no domínio que deseja exportar o relatórios <br>
> - Um Usuário com permissão de leitura no Active Directory <br>

Olá, você tem duas opções para configurar Hércules Ad<br>

#### Opção 01

ASSISTA O VÍDEO DE INSTALAÇÃO [CLIQUE AQUI](https://www.youtube.com/watch?v=0YtyO9l-E_A&list=PL6X1uOqoBPc2E1GGCj2UY2gC6RYqY1Sxz) <br>

#### Opção 02 <br>

SIGA O PASSO A PASSO ABAIXO:

#### Passo 1:  <br>
Verifique se seu computador está usando o PowerShell V.5 ou versão superior<br>

Caso SIM - AVANCE PARA O PASSO 2  <br>
Caso NÃO - CLIQUE [AQUI](https://learn.microsoft.com/pt-br/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.5) para baixar o PowerShell V.5 ou posterior e faça a instalação.

#### Passo 2:  <br>
Verifique se Excel que você está usando é o 2016 ou posterior  <br>
somente a partir da versão 2016 é possível usar o Power Query<br>

Caso SIM - AVANCE PARA O PASSO 4 <br>
Caso NÃO - NÃO PROSSIGA COM A INSTALAÇÃO

[[Parei o tutorial aqui]]

#### Passo 3: <br>

Realizar configuração do Script-Hercules

Baixe a pasta zipada Script-Hercules [AQUI](https://github.com/Wanderson304/Script-Hercules-AD/blob/main/Script-Hercules.rar) <br>
Botão de Download fica na direita superior da janela <br>

![image](https://github.com/user-attachments/assets/bd7e60d6-587a-49d0-90a9-62b5c8281441)


> [!IMPORTANT]
> - Você deve baixar apenas a pasta **Script-Hercules** em seguida extrair<br>
> - A pasta **Script-Hercules** deve ser única. Deve existir uma única pasta com esse nome dentro da unidade C:// do seu computador<br>

Após baixar a pasta zipada **Script-Hercules** Extraia para o mesmo nome  <br>

[[ATENÇÃO:]] 
Dentro da pasta **Script-Hercules** não pode ter outra pasta **Script-Hercules**


Agora jogue a pasta **Script-Zeus** para dentro da unidade C:\ do seu Sistema


![image](https://github.com/user-attachments/assets/866c3904-1497-4d1e-98f3-e7cea0bb09fa)

#### Passo 4 <br>

Adicionar o caminho **C:\Script-Hercules** na lista confiável do Excel <br>

No link abaixo eu uso um exemplo do Script-Zeus, mas o passo a passo se aplica ao Script-Hercules <br>
[CLIQUE AQUI PARA VER O PASSO A PASSO](https://www.youtube.com/watch?v=wvFBICwTgbs&list=PL6X1uOqoBPc0Um6L5r65NFr4sQ2YkvoNH&index=35) <br>

#### Passo 5 <br>

Instalar RSAT<br>

[[ATENÇÃO]]

Não recomendamos rodar esse Script dentro do servidor de AD, com a ajuda do RSAT você pode importar o modulo do Windows AD em uma máquina cliente<br>
Abaixo duas opções de tutoriais sobre como instalar o RSAT de diversas maneiras, em um cliente Windows,mas você pode verificar outras formas <br>

[INSTALAR RSAT OPÇÃO 1](https://www.varonis.com/pt-br/blog/powershell-active-directory-module) <br>
[INSTALAR RSAT OPÇÃO 2](https://www.itprotoday.com/powershell/how-to-import-the-powershell-active-directory-module) <br>

#### Passo 6 <br>

Usar o Script-Hercules <br>

Após a instalação do RSAT e com posse de uma conta/usuário de leitura do seu servidor do Active Directory 

Navegue até o arquivos Hercules_app.ps1 que fica em C:\Script-Hercules\App

Execute o arquivo e agora você já pode exportar os relatórios <br>

![image](https://github.com/user-attachments/assets/40ea8d42-31c9-45ef-9c86-8356fc94ccfb)


Pronto agora é aproveitar ⚡️🔱⚡️ 🏛️ ⚡️🔱⚡️ !!!

Caso enfrente problemas durante a instalação ou o uso do Script Hércules acesse o fórum de ajuda:

[CLIQUE AQUI PARA ABRIR O Fórum DE AJUDA](https://github.com/Wanderson304/Script-Hercules-AD/issues) <br>

<< [VOLTAR PARA TELA INICIAL](https://github.com/Wanderson304/Script-Hercules-AD) <br>