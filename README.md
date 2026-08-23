# flaviosantos10193.com.br

Site de **Flávio Henrique Pinto dos Santos, 10193** — candidato a Deputado Estadual por São Paulo
(Republicanos). Cliente da Idealis.

Uma tela só: cargo, **nome civil completo**, número e a identificação de quem financia o anúncio.
Sem navegação.

⚠️ **O título da página é o nome CIVIL, não o nome de campanha** — decisão do CEO em 23/08/2026,
para que o revisor do rótulo de anúncio case o nome impresso na página com o nome do documento
cadastrado na conta de anúncios, sem depender de interpretação.

## ⚠️ Por que este domínio existe

O site anterior, `bombeiroflaviosantos.com.br`, teve o **rótulo de anúncio reprovado duas vezes**
pela plataforma (Meta/Google, categoria "assuntos sociais, eleições ou política"). A primeira
reprovação foi resolvida em 20/08/2026 com a linha de responsabilidade no rodapé; a segunda
levou à decisão do CEO em 23/08/2026 de publicar, **em domínio novo, uma versão sem o termo
"bombeiro"** — só nome e número — enquanto a aprovação não sai.

⚠️ **Os DOIS domínios servem esta mesma página**, por decisão do CEO em 23/08/2026:
`flaviosantos10193.com.br` e `bombeiroflaviosantos.com.br`. Como o GitHub Pages aceita **um**
domínio personalizado por repositório, a página vive **duplicada nos dois repositórios** — a
única diferença entre eles é o `CNAME` e as três URLs que a página usa para se auto-referenciar
(`canonical`, `og:url`, `og:image`).

**Ao alterar esta página, altere as duas.** Mudar só uma faz os domínios divergirem em silêncio.

⚠️ **Nenhuma ocorrência da palavra "bombeiro" pode voltar a este repositório** — nem no texto, nem
no `alt` de imagem, nem em URL de rede social (o perfil do candidato é `@bombeiroflaviosantos`, e
foi por isso que o link do Instagram não veio junto). É a razão de o domínio existir.

## Como está publicado

| | |
|---|---|
| **Hospedagem** | GitHub Pages, servindo a raiz da branch `main` |
| **Domínio** | `flaviosantos10193.com.br`, declarado no arquivo `CNAME` |
| **DNS** | Cloudflare — 4 `A` na raiz para os IPs do GitHub Pages e `CNAME www`, **todos sem proxy** |
| **Registrador** | Registro.br (titular: o próprio cliente) |
| **HTTPS** | certificado emitido pelo GitHub; exige que o DNS resolva **sem** proxy da Cloudflare |

Publicar é empurrar para a `main` — não há build.

## Arquivos

```
index.html               a página inteira: HTML, CSS e conteúdo, sem dependência externa
assets/flavio.jpg        retrato do candidato
scripts/confere-visual.js mede transbordo em Chrome de verdade (ver abaixo)
CNAME                    o domínio, exigido pelo GitHub Pages
```

## Como conferir a página antes de publicar

O navegador do harness não compõe quadro com o painel fechado e devolve medida falsa. A
conferência que vale usa Chrome de verdade:

```bash
python -m http.server 8099 --directory .
node scripts/confere-visual.js
```

Ele mede transbordo em 360, 414, 768 e 1280 px e salva um PNG por largura (ignorados pelo git).

## De onde veio cada informação da página

| Afirmação | Fonte |
|---|---|
| Candidato a Deputado Estadual, Republicanos, São Paulo | Convenção do partido, noticiada por A Tribuna, Costa Norte e BS9 (01–03/08/2026) |
| **Número de urna 10193** | O CEO, ao comprar o domínio `flaviosantos10193.com.br` e pedir a página com "nome e número apenas" (23/08/2026) |
| Nome civil e CNPJ da campanha | Comprovante de inscrição da Receita Federal — CNPJ 68.461.977/0001-40, dígitos verificadores conferidos por cálculo |
| Titularidade do domínio anterior | RDAP do Registro.br — Flavio Henrique Pinto dos Santos |

## ⚠️ Pendências conhecidas

1. **O número de urna não foi conferido em fonte oficial** (TSE). Ele veio do CEO, que é fonte
   legítima de decisão, mas **não é o registro do tribunal** — se houver divergência, o site
   publica um dado errado. Conferir no DivulgaCand quando a lista estiver disponível.
2. **O retrato está em 150×150 px**, herdado do site anterior — capturado do perfil público do
   Instagram, o maior tamanho que ele expõe. Exibido em 132 px não aparenta baixa qualidade, mas
   não serve para uso maior. Ao receber a foto oficial, basta substituir `assets/flavio.jpg`.
3. **Sem card de compartilhamento próprio** (`og:image` aponta para o retrato). Em campanha
   brasileira o link circula sobretudo no WhatsApp, e o card 1200×630 é o que a maioria vê antes
   de abrir — vale criar, como já existe no site do Fábio Arruda.
