# FTV Arena Pro 27

Simulador de futevôlei 2x2 em 3D que roda no navegador do celular e do PC.

**Jogar:** https://mdhigino.github.io/ftv-arena-pro-27/

- Personagens e animações: Mixamo (Adobe)
- 3D: three.js

## Aplicativo para Windows

O instalador do Windows pode ser baixado na aba **Actions**, na execução mais recente de **Build Windows installer**, em **Artifacts**. Baixe e extraia o ZIP do artefato; execute o arquivo `.exe` para instalar o jogo. O artefato de teste fica disponível por 30 dias.

O instalador de teste não é assinado digitalmente; o Windows pode exibir um aviso do SmartScreen. Só execute instaladores baixados das Actions deste repositório.

O aplicativo tenta usar renderização WebGL por software quando a GPU ou o driver não oferece suporte. Isso pode reduzir o desempenho; atualizar o driver de vídeo também pode ajudar.

Para criar o instalador localmente, use Windows com Node.js 22 ou superior:

```sh
npm ci
npm run dist:win
```

O instalador será criado em `dist/`. Depois de instalar, o jogo pode ser adicionado ao Steam em **Adicionar um jogo > Adicionar um jogo não Steam**.

O three.js é empacotado no aplicativo. A conexão com a internet ainda é necessária para carregar a fonte web do jogo; o restante dos arquivos do jogo acompanha o instalador.
