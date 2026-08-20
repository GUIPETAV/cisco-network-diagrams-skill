---
name: cisco-network-diagrams
description: Biblioteca com os 308 ícones oficiais da Cisco (Cisco Systems Corporate Iconography) e o passo a passo para montar diagramas/topologias de rede com eles no Miro, no Figma ou em qualquer outra ferramenta conectada. Use esta skill sempre que o usuário pedir para desenhar, montar ou representar uma topologia de rede, um diagrama com roteador/switch/firewall/servidor/etc, ou mencionar ícones Cisco, mesmo que não diga explicitamente "use a skill" ou não cite o Miro/Figma por nome. Também use quando o usuário pedir para identificar, explicar ou listar ícones de equipamentos de rede.
---

# Diagramas de Rede com Ícones Oficiais Cisco

Esta skill dá acesso a uma biblioteca local com os 308 ícones oficiais da
"Cisco Systems Corporate Iconography" (o pacote que a própria Cisco
disponibiliza para uso livre, sem alteração, em materiais e diagramas) e
ensina como usá-los para montar diagramas de rede em diferentes ferramentas.

Use esta skill para DUAS coisas:
1. **Consulta**: identificar/explicar qual ícone representa um equipamento.
2. **Construção**: montar diagramas de verdade no Miro, no Figma, ou exportar
   os ícones para qualquer outro lugar (Word, PowerPoint, HTML, SVG etc.).

## 1. A biblioteca de ícones

Todo o índice está em `reference/icons.json`. Estrutura de cada entrada:

```json
{
  "id": "router",
  "name": "Router",
  "file": "assets/icons/router.png",
  "category": "routing_l3",
  "curated": true,
  "description": "Opera na Camada 3 (Rede) do modelo OSI...",
  "glossary_name": "Router (Roteador)",
  "function": "Opera na Camada 3 (Rede) do modelo OSI...",
  "when_to_use": "Ponto de saída de uma LAN para a WAN/Internet..."
}
```

- `file` é relativo à raiz desta skill — o caminho completo do arquivo de
  imagem é `assets/icons/<id>.png`.
- **Os ícones são PNG em RGB, não os JPEG/CMYK originais da Cisco.** Os
  arquivos que a Cisco distribui são JPEG em CMYK (espaço de cor de
  impressão) — isso quebra silenciosamente em ferramentas web/colaborativas
  (Miro, Figma/FigJam, navegadores): o ícone sobe em branco ou com cor
  errada. Este pacote já traz todos os 308 ícones pré-convertidos pra PNG/RGB
  (mesma imagem, cor certa, e de quebra ~4x menor). Sempre use o `.png` daqui
  — nunca reconverta a partir de um `.jpg` CMYK externo sem passar por
  `Image.open(path).convert('RGB')` (Pillow) antes.
- **Todos os 308 ícones têm `description`** (1-2 frases explicando o que o
  equipamento é/faz) — use esse campo para responder qualquer pergunta do
  tipo "o que é o ícone X" ou "que ícone eu uso pra Y", mesmo sem montar
  nenhum diagrama.
- **29 ícones têm também `"curated": true`** — os equipamentos mais comuns em
  topologias de sala de aula/empresa (roteador, switch, firewall, servidor,
  access point, cloud, etc.), com o contexto pedagógico completo: além de
  `description`, também `glossary_name`, `function` (função detalhada) e
  `when_to_use` (quando usar no diagrama). Prefira estes ao montar um
  diagrama didático — são os mais relevantes para o curso.
- Os outros ~279 têm `"curated": false` e só o campo `description` (sem
  `function`/`when_to_use` detalhados) — são o restante do catálogo oficial
  da Cisco (equipamentos legados, produtos específicos, ícones diversos como
  pessoas, prédios, telefones). Use-os quando o usuário pedir um equipamento
  específico que não está entre os 29 curados, ou pedir a explicação de um
  ícone que apareça no catálogo completo.

### Como encontrar o ícone certo

Não carregue o `icons.json` inteiro na conversa se não precisar — ele tem
~300 entradas. Em vez disso, busque nele (grep/leitura filtrada) pelo nome
do equipamento que o usuário mencionou. Normalize a busca (minúsculas, sem
acento) e tente variações em inglês, já que os nomes originais da Cisco são
em inglês (ex.: usuário pede "roteador" → procure por "router").

Se não achar nada parecido, avise o usuário que aquele equipamento
específico não está no pacote oficial da Cisco, e ofereça o ícone genérico
mais próximo (ex.: "Generic appliance", "Generic gateway", "Generic
processor" existem exatamente para esse caso).

## 2. Montando o diagrama

Depois de decidir quais ícones usar, siga o fluxo da ferramenta-alvo.

### No Miro

O Miro já está conectado nesta conversa via MCP. Para cada ícone:

1. `Miro:image_get_upload_url` apontando para o board (`miro_url`), passando
   `x`, `y`, `width` e opcionalmente `title` — isso já cria o placeholder de
   posição.
2. Faça o upload do arquivo (`assets/icons/<id>.png`) para a `upload_url`
   retornada (PUT com `Content-Type: image/png`).
3. Repita para cada dispositivo da topologia, espaçando as coordenadas
   (x, y) para não sobrepor.
4. Depois de posicionar os ícones, conecte-os: leia `Miro:canvas_get_canvas_composer_skill`
   e use `Miro:canvas_create_from_svg` para desenhar as linhas/conectores
   entre os ícones já criados (ou adicione texto/setas simples).
5. Nomeie cada ícone com um `text` do Miro por baixo (ex.: "SW-CORE-01"),
   já que os JPGs não têm legenda embutida.
6. Termine com `Miro:board_show` para exibir o resultado ao usuário.

Alternativa mais simples para poucos ícones: use `Miro:image_create` com
`image_url`, mas como os ícones são locais (não têm URL pública), o caminho
`image_get_upload_url` + upload é o que funciona.

### No Figma (design) ou FigJam (board)

O Figma/FigJam já está conectado nesta conversa via MCP. Diferencie pela
URL: `figma.com/design/...` = arquivo de design, `figma.com/board/...` =
FigJam.

1. Se precisar de um arquivo novo, use `figma:create_new_file` (skill
   `figma-create-new-file`) com `editorType: "design"` ou `"figjam"` — ou
   peça a URL de um arquivo existente ao usuário.
2. Leia a skill `figma-use` (e `figma-use-figjam` se for FigJam) antes de
   chamar `use_figma`, como qualquer edição no Figma exige.
3. Faça upload de cada ícone com `Figma:upload_assets` (bytes do
   `assets/icons/<id>.png`) — isso devolve uma URL de upload por imagem.
   - **Sempre passe `scaleMode: "FIT"`, nunca `"FILL"`.** Os ícones da Cisco
     não são quadrados (ex.: o roteador é ~77×52) — `FILL` estica/corta a
     imagem pra preencher o nó; `FIT` encaixa sem distorcer nem cortar.
   - Uploads às vezes retornam `504 Gateway Timeout` — não é erro seu; peça
     uma URL de upload nova (`upload_assets` de novo) e reenvie só aquele
     ícone.
4. Use `Figma:use_figma` para posicionar os nós de imagem e desenhar as
   conexões (linhas em design; `figma.createConnector()` em FigJam) —
   verifique o resultado com `node.screenshot()` antes de finalizar.
5. Rotule cada nó com uma camada de texto (nome do equipamento).

### Em qualquer outra ferramenta

Os arquivos em `assets/icons/*.png` são imagens comuns — podem ser inseridos
em qualquer lugar que aceite upload de imagem (Word, PowerPoint, Google
Slides, HTML, SVG, draw.io, Canva etc.). Ao gerar um documento (docx/pptx/
HTML), basta ler o arquivo do caminho indicado em `file` e inserir como
imagem normalmente, usando a skill de documento apropriada (docx, pptx...).

## 3. Convenções de diagrama (para ficar didaticamente correto)

Ao montar a topologia, siga as mesmas convenções usadas nos materiais desta
disciplina:

- Linha cheia reta = Ethernet cabeado (cobre)
- Linha cheia em zigue-zague = fibra óptica
- Linha tracejada = enlace lógico/sem fio
- Raio (relâmpago) = enlace serial (link WAN)
- Cloud = qualquer rede fora do escopo do diagrama (Internet, provedor)

## 4. Licença

Os ícones são de marca registrada da Cisco. A Cisco autoriza uso livre em
diagramas e materiais, mas não permite alterar os ícones (redesenhar,
recolorir o desenho, distorcer proporção). A conversão CMYK→RGB feita neste
pacote é uma correção técnica de compatibilidade (mesma cor, outro espaço de
cor), não uma alteração visual — está ok. O que não vale é redesenhar o
ícone, mudar a cor do desenho, ou esticar/cortar a imagem (por isso a seção
2 pede `scaleMode: "FIT"`, nunca `"FILL"`). Sempre use os arquivos como estão
em `assets/icons/`.

## 5. Ponteiro de contexto

Se o pedido for só "que ícone eu uso pra representar X", responda direto a
partir do `icons.json` — não é preciso abrir nenhuma ferramenta externa.
Só entre no fluxo do Miro/Figma (seção 2) quando o usuário pedir para
efetivamente **criar/montar** o diagrama em algum lugar.
