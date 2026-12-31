# Flash Studio Plus

Versão **não oficial** do [Flash Studio / Orca-Flashforge](https://github.com/FlashForge/Orca-Flashforge) 1.7.15, com funções extras para a **FlashForge AD5X**. Sem vínculo com a FlashForge. Use por sua conta e risco.

*Unofficial fork of Orca-Flashforge 1.7.15 adding AD5X filament sync and printing without dismissing the "print finished" notice first.*

## Download
Instalador para Windows 64 bits em [Releases](https://github.com/hanielcedraz/flash-studio-plus/releases/latest). Depois de instalar, copie a `FlashNetwork.dll` (passo 2 de "Como usar no Windows") para a pasta de instalação.

## Funções extras

### 1. Sincronizar filamentos da AD5X
O botão **"Sync List from Device"**, que no original aparece só nas Creator 5 e Creator 5 Pro, agora aparece também com o perfil da **AD5X**. Um clique traz para o fatiador os filamentos configurados na impressora.

### 2. Imprimir sem limpar o aviso de fim de impressão
No original, a impressora com o aviso de "impressão concluída" na tela não recebe um novo trabalho até você apertar OK nela ou clicar em *clean* no programa. Aqui:

- a impressora continua na lista de envio quando está como concluída ou cancelada;
- ao enviar com a opção de imprimir imediatamente, o programa manda o "clean" antes do arquivo;
- impressoras com impressão em andamento continuam fora da lista.

> **Atenção:** o programa não tem como saber se a peça anterior foi retirada. **Esvazie a mesa antes de enviar**, senão o bico pode bater nela e causar danos.

### 3. Nome próprio
Aparece como **Flash Studio Plus**, para não ser confundido com o oficial.

### 4. Avisos ao imprimir
- Se a impressora estiver ocupada, a janela de envio diz que ela está imprimindo (ou pausada, ou com erro), em vez de "nenhuma impressora livre".
- Antes de imprimir, o programa pergunta se a mesa está vazia. Respondendo "não", nada é enviado.

### 5. Português do Brasil
Disponível em Preferências. A tradução do OrcaSlicer passou a ser incluída, e os textos próprios da FlashForge foram traduzidos.

## O que foi testado
Windows, AD5X:

- sincronização dos filamentos com o botão "Sync List from Device";
- envio e impressão com o aviso de fim na tela, pela nuvem.

Os avisos ao imprimir (item 4) ainda não foram testados com a impressora.

 Envio por rede local (LAN), macOS e Linux não foram testados.

## Como usar no Windows
1. Compile (abaixo). O resultado fica em `build\Orca-Flashforge`.
2. Coloque na mesma pasta do executável a `FlashNetwork.dll` do instalador oficial **1.7.15**. Ela é fechada, da FlashForge, e não está neste repositório. Para extrair sem instalar: `instalador.exe /extract:"C:\pasta"`. A DLL de outra versão (testado com a 1.7.19) faz o programa travar ao enviar pela nuvem.
3. Para não misturar as configurações com as do programa oficial, crie uma pasta vazia `data_dir` ao lado do executável.

Não aceite atualizações oferecidas pelo programa: a versão oficial não tem estas funções.

## Compilação
Na branch `plus-ad5x`, com Visual Studio 2022, CMake, Git e Strawberry Perl, rode `build_release_vs.bat`. Se faltar memória no cabeçalho pré-compilado (erros C3859/C1076), reduza o paralelismo:

```
cmake --build . --config Release --target ALL_BUILD -- -m:1 -p:CL_MPCount=4
```

---

# Orca-Flashforge
Orca-Flashforge is an open source slicer for FDM printers.

# How to compile
- Windows 64-bit  
  - Tools needed: Visual Studio 2022, CMake, Git, Strawberry Perl.
  - Run `build_release.bat` in `x64 Native Tools Command Prompt for VS 2022`

- Mac 64-bit  
  - Tools needed: Xcode, CMake, Git, gettext, Automake, Perl
  - run `build_release_macos.sh`

# License
Orca-Flashforge is licensed under the GNU Affero General Public License, version 3. Orca-Flashforge is based on Orca Slicer by SoftFever.

Orca Slicer is licensed under the GNU Affero General Public License, version 3. Orca Slicer is based on Bambu Studio by BambuLab.

Bambu Studio is licensed under the GNU Affero General Public License, version 3. Bambu Studio is based on PrusaSlicer by PrusaResearch.

PrusaSlicer is licensed under the GNU Affero General Public License, version 3. PrusaSlicer is owned by Prusa Research. PrusaSlicer is originally based on Slic3r by Alessandro Ranellucci.

Slic3r is licensed under the GNU Affero General Public License, version 3. Slic3r was created by Alessandro Ranellucci with the help of many other contributors.

The GNU Affero General Public License, version 3 ensures that if you use any part of this software in any way (even behind a web server), your software must be released under the same license.

Orca-Flashforge includes a pressure advance calibration pattern test adapted from Andrew Ellis' generator, which is licensed under GNU General Public License, version 3. Ellis' generator is itself adapted from a generator developed by Sineos for Marlin, which is licensed under GNU General Public License, version 3.

The flashforge networking plugin is based on non-free libraries from FlashForge. It is optional to the Orca-Flashforge and provides extended functionalities for FlashForge printer users.
