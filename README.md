# Estúdio de Glifos

Primeiro protótipo de um editor de fontes pensado para celular Android. A pessoa desenha letras e símbolos com o dedo, testa uma palavra e exporta o trabalho como arquivo `.otf` diretamente no navegador.

## O que já dá para fazer

- Desenhar A–Z, a–z, números, pontuação e 24 glifos de uso privado.
- Desfazer o último traço, apagar ou trocar de caractere.
- Guardar rascunhos no armazenamento local do navegador do aparelho.
- Testar texto com os glifos criados e exportar uma fonte OTF no próprio dispositivo.
- Funciona sem conta e não envia desenhos para servidor.

## Teste local

Abra `index.html` em um navegador moderno com `opentype.min.js` ao lado. Para instalar como aplicação web e testar no celular, publique os arquivos num servidor HTTPS (por exemplo, GitHub Pages quando a visibilidade e as opções do repositório permitirem).

## Limites importantes

- Um desenho exportado é um glifo dentro da fonte — não cria um novo ponto no padrão Unicode.
- Os símbolos próprios são mapeados para a área de uso privado (U+E000 em diante). Para outra pessoa vê-los corretamente, ela precisa usar/instalar a mesma fonte e o aplicativo precisa aceitar esses códigos e fontes.
- Android pode restringir a instalação de fontes por fabricante/versão. Um jogo ou aplicativo de terceiros, incluindo Virtual Droid, só usará essa fonte se oferecer uma opção própria para importar ou selecionar fontes externas. O editor não pode forçar outro aplicativo a trocar a fonte.
- A exportação OTF e a instalação devem ser testadas em aparelhos e aplicativos reais antes de prometer compatibilidade.
- Este é um protótipo inicial: não oferece recursos avançados de desenho tipográfico, ligaturas, kerning, controle de curvas Bézier, instalação direta de fontes nem sincronização em nuvem.
- A biblioteca `opentype.js` é distribuída com sua licença MIT em `OPENTYPE-LICENSE.txt`.

## Próximos passos possíveis

1. Testar desenho e geração do arquivo num Android real.
2. Verificar se o arquivo abre e pode ser usado em aplicativos/font installers compatíveis.
3. Melhorar edição de contorno, espaçamento e escolha do mapeamento dos símbolos privados.
4. Só depois decidir se vale publicar uma versão web/app para outras pessoas.
