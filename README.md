# Classificador de sementes por imagem

App web (PWA) que analisa fotos de amostras de sementes direto no celular: separa cada semente, mede tamanho e classifica pela cor.

- **Telas:** Fotos, Mapa, Resultado, Gráficos e Ajustes
- **Matéria:** soja (IN 11/2007) ou milho (IN 60/2011), com peneiras de cada uma
- **Receitas:** 3 receitas-modelo por matéria (grão comercial, semente rigorosa, triagem rápida), além das receitas que você criar
- **Classes:** normal, ardida, queimada, mofada, esverdeada, vermelha, muito branca, estriada, manchada, partida, quebrada/amassada, fragmento/impureza
- **Gráficos:** composição, classes por foto, contagem, histograma de comprimento, dispersão de tamanho e de cor, peneiras
- **Mapa da amostra:** contorno e número de cada semente na cor da classe, mais um mapa de cor por pixel
- **Contagem:** compara as sementes detectadas com a quantidade colocada em cada foto
- **Enquadramento** na IN 11/2007 da soja (Grupo II Padrão Básico, Grupo I Tipos 1 e 2)
- **Tamanho:** comprimento, largura e estimativa por peneira de furo redondo, com calibração por régua
- **Calibração por perfis:** você marca sementes de exemplo, o app aprende as cores e salva o perfil no aparelho
- **Saídas:** laudo, CSV e imagem do mapa, com compartilhamento

Toda a análise roda no navegador. Nenhuma foto é enviada para servidor.

## Publicar no Vercel

1. Em vercel.com, toque em **Add New → Project** e importe este repositório.
2. Framework: **Other**. Não precisa de comando de build.
3. Toque em **Deploy**. Cada push na branch `main` publica de novo.

Para instalar no celular, abra o endereço no Chrome (Android) e toque em **Instalar app**. No iPhone, use **Compartilhar → Adicionar à Tela de Início**.

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O app inteiro (HTML, CSS e JS) |
| `manifest.webmanifest` | Nome, ícones e cores para instalar |
| `sw.js` | Service worker para uso offline |
| `icon-192.png`, `icon-512.png` | Ícones |
| `vercel.json` | Cabeçalhos do service worker e do manifest |

Ao mudar o `index.html`, aumente a versão em `sw.js` (por exemplo `sementes-v5` → `sementes-v6`) para os celulares receberem a atualização.

## Limites

A foto mostra só a casca da semente. Defeitos internos (fermentados, germinados, danos por inseto, imaturos, chochos) e umidade não aparecem. Use o resultado como triagem e confirme os casos limite na análise manual.
