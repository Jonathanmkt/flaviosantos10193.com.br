# Histórico do projeto — flaviosantos10193.com.br

Diário append-only. Entrada mais recente no topo.

## 2026-08-23 — Nascimento do site: nome e número, sem o termo "bombeiro"

**O quê:** Repositório e site criados do zero. Uma tela: retrato, "Deputado Estadual" como título
de maior peso, "Flávio Santos" como nome de campanha, o nome civil completo em texto visível
logo abaixo, bloco sólido com o número **10193**, partido e estado, e o rodapé com a linha de
responsabilidade e o CNPJ da campanha. A identidade visual (azul, amarelo e vermelho) veio do
site anterior; o conteúdo foi reduzido ao que o CEO pediu — "nome e número apenas".

**O que ficou DE FORA, de propósito:** a palavra "bombeiro" em qualquer forma, a menção a
guarda-vidas, o lema, a lista de recordes esportivos e **o link do Instagram** — o perfil é
`@bombeiroflaviosantos`, e a URL traria de volta exatamente o termo que motivou o domínio novo.

**Por quê:** o rótulo de anúncio do `bombeiroflaviosantos.com.br` foi reprovado **de novo**, mesmo
depois da correção de 20/08/2026 que pôs o nome civil e o CNPJ no rodapé. Decisão do CEO em
23/08/2026: publicar em domínio novo uma versão sem o termo, e manter o site antigo no ar e
intacto até a aprovação sair. O rodapé de identificação do financiador **permaneceu**, porque
aquela correção continua sendo exigência da plataforma — o que mudou foi o nome de campanha, não
a regra.

**Conferido:** Chrome de verdade (`playwright-core`, canal `chrome`) em 360, 414, 768 e 1280 px —
**transbordo 0** nas quatro larguras, sem rolagem horizontal. Varredura por "bombeir" em todo o
repositório: **nenhuma ocorrência**.

**Ainda em 23/08, duas correções do CEO na mesma rodada:**
1. **O título passou a ser o nome civil completo** ("Flávio Henrique Pinto dos Santos"), no lugar
   do nome de campanha "Flávio Santos" — a linha de apoio que repetia o nome civil saiu, por ter
   virado redundante, e a escala do `h1` desceu para `clamp(26px,6.2vw,38px)` para o nome longo
   caber em duas linhas no telefone. O objetivo é o revisor casar o nome da página com o do
   documento cadastrado na conta de anúncios, sem interpretar nada.
2. **`bombeiroflaviosantos.com.br` passou a servir esta mesma página.** O rodapé deixou de citar o
   domínio, justamente para que o arquivo sirva aos dois; o que difere entre os repositórios é só
   o `CNAME` e as três URLs de auto-referência.

**Arquivos-chave:** `index.html`, `CNAME`, `assets/flavio.jpg`, `scripts/confere-visual.js`.
