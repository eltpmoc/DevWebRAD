# DevWebRAD

IDE visual para criar aplicações web no estilo do Delphi: você desenha a página, liga os componentes ao banco de dados e a IDE gera o projeto completo.

![Tela principal do DevWebRAD](img/devwebrad.webp)

Gera projetos em **Node.js (JavaScript e TypeScript)**, **Python/Flask**, **PHP**, **Laravel** e **HTML estático**. O código gerado continua funcionando sem a IDE.

## Baixar

| Sistema | Arquivo | Situação |
|---|---|---|
| Windows 10/11 (64 bits) | [DevWebRAD-1.0.0-windows-x64.zip](https://github.com/eltpmoc/DevWebRAD/raw/refs/heads/main/release/windows/DevWebRAD-1.0.0-windows-x64.zip) | Versão 1.0.0 |
| macOS 26 ou mais novo | [DevWebRAD-1.0.0-macos-x86_64.dmg](https://github.com/eltpmoc/DevWebRAD/releases/download/v1.0.0-macos/DevWebRAD-1.0.0-macos-x86_64.dmg) | Versão 1.0.0 |

## Instalar no Windows

1. Baixe o arquivo `.zip` e extraia a pasta inteira para um lugar onde você possa gravar, como `Documentos`. Evite `Arquivos de Programas`: a IDE guarda as configurações na própria pasta.
2. Abra `DevWebRAD.exe`.

O programa ainda não tem assinatura digital, por isso o Windows pode mostrar um aviso na primeira vez. Para conferir se o download está íntegro, compare o resultado deste comando com o arquivo `.sha256` da mesma pasta:

```powershell
Get-FileHash .\DevWebRAD-1.0.0-windows-x64.zip
```

## Instalar no macOS

1. Baixe o `.dmg`, abra e arraste o **DevWebRAD** para a pasta **Applications** (Aplicativos).
2. Abra o DevWebRAD. O programa ainda não é notarizado pela Apple, por isso o macOS bloqueia a primeira abertura: vá em **Ajustes do Sistema › Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.

O aplicativo é para Mac com processador Intel. Em Mac com Apple Silicon ele depende do Rosetta e ainda não foi testado. Nesta versão, a IDE não conecta a bancos MySQL e PostgreSQL no Mac; o SQLite funciona.

Para conferir o download, compare o resultado deste comando com o arquivo `.sha256` da [mesma página](https://github.com/eltpmoc/DevWebRAD/releases/tag/v1.0.0-macos):

```bash
shasum -a 256 DevWebRAD-1.0.0-macos-x86_64.dmg
```

## Executar os projetos

Para executar os projetos criados, instale a tecnologia que você escolher: Node.js, Python 3 ou PHP. O manual abre com `F1`, dentro da IDE.

## Sobre este repositório

Aqui ficam só as versões compiladas; o código-fonte não está incluído. O DevWebRAD usa o Qt 6 (LGPL v3) e outras bibliotecas livres, com as licenças na pasta `licencas` do pacote (no macOS, `Licencas`, dentro do `.dmg`).
