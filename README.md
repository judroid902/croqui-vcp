# Croqui de Vistoria

App para desenhar o croqui da vistoria no tablet, sobre grade de 0,5 m, e exportar em PNG, PDF (com fotos), DXF (CAD) e JSON.
Funciona sem internet depois de instalado. Os croquis, as fotos e os usuários ficam salvos só no aparelho; este repositório contém apenas o programa.

Versão atual: 0.10.0 — usabilidade no tablet: cartões com Cancelar e Confirmar sempre visíveis (sem rolar no tablet deitado); parede com medida grande, ajustes de ±5 e ±10 cm e escolha da ponta que anda (A ou B) nos botões ou tocando nela no desenho, com prévia tracejada; nome do ambiente por balões, sem teclado; acabamentos em abas Piso/Parede/Teto com faixas desenhadas; portas, janelas, pilares e escadas em abas com ícones; teclado sem vírgula (3-2-5 = 3,25 m); barra de medida enquanto desenha paredes e medição em sequência com as paredes numeradas. Na 0.9.1: terreno em Ambiente → Terreno, desenhado como as paredes (com a medida de cada lado), com muro, tipo, altura e vizinho por lado e trava depois de definido; portões nos muros; vários imóveis na mesma vistoria (exportação de todos, com opção de desmarcar); pavimentos em ordem de altura; Conquistas em Meu perfil; exportar com "Croqui finalizado" em destaque e norte/terreno pendentes; lixeira nos botões de excluir; correção dos Quantitativos vazios. Na 0.9: barra de cima com ícones e engrenagem de configurações (com a versão do app e as novidades), pavimentos em coluna com ícone por tipo, excluir o acabamento de uma parede só, paredes externas achadas pelo app, portões (elevação, pedestres e conjunto), escadas automáticas (reta, L e U), definir afastamento a partir de um ponto, cotas de afastamento do terreno no PNG/PDF/DXF, técnico do croqui (autor × feito para mim) e tela Meu perfil com marcos. Na 0.8: conferir paredes uma a uma, paredes numeradas por ambiente com acabamento por face, códigos de esquadria por tipo (P1, J1…), quantitativos por ambiente, cobertura (telhados, calhas, rufos, platibandas), terreno de referência com fachada, nota junto à bússola. Na 0.7: quantitativos (pisos, revestimento de paredes por faixa, tetos, rodapé, vedação por tipo, esquadrias, pilares, piscina e instalações) na tela, no PDF e em planilha CSV para orçamento; Compartilhar explica e oferece alternativa quando o Android recusa o arquivo (DXF e JSON). Na 0.6: importação de desenho pronto: DXF (linhas editáveis, paredes e notas), PDF e imagem (fundo em escala, com calibração) e o JSON exportado pelo próprio app. Desde a 0.5: entrada por PIN com lista de croquis de cada desenhista, esquadrias, ambiente contornado pelas paredes, acabamento de parede por faixas de altura, instalações de esgoto e drenagem, norte real com giro do desenho na exportação.

Para importar PDF, o tablet precisa de internet no momento da importação (o leitor de PDF é carregado da internet). DXF, imagens e JSON importam sem internet.

## Instalar no tablet

1. Abra o endereço do GitHub Pages deste repositório no Chrome do tablet (precisa de internet só nesta vez).
2. Toque em **⋮ → Instalar app** (ou "Adicionar à tela inicial").
3. Use pelo ícone **Croqui**: abre em tela cheia, sem barra de endereço, e funciona offline.
4. No primeiro acesso, cadastre o administrador (nome e PIN de 4 números). Ele cadastra os demais desenhistas.

## Publicar uma versão nova

1. Substitua os arquivos alterados (normalmente só `index.html`).
2. Em `sw.js`, mude `VERSION` (ex.: `croqui-v0.9.1` → `croqui-v0.9.2`).
3. No tablet, abra o app com internet e feche/abra de novo para carregar a versão nova.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | o app inteiro |
| `manifest.webmanifest` | nome, ícone e abertura em tela cheia |
| `sw.js` | guarda o app no aparelho para funcionar offline |
| `icons/` | ícones da tela inicial |
