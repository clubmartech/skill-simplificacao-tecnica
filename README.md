# simplificacao-tecnica

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Simplifica conteúdo técnico sem falsificá-lo e o transforma em peça com gancho em seis formatos: divisão de tela (antes e depois, mito e fato, expectativa e realidade), educativo, curiosidade, lista, notícia e cômico. Avalia cenários e roteiros por várias óticas (leigo, especialista, cético, marca, plataforma) e aplica guard-rails de ética e humor, propondo caminhos alternativos.

**Quando usar.** Use para "simplifica isso", "explica para leigo", "descomplica esse tema", "deixa esse conceito interessante", "versão engraçada", "post leve sobre".

**Quando não usar.** NÃO use para roteiro de vídeo completo (`ganchos-de-video`), artigo ou verbete (`redacao-editorial`) nem peça visual (`infograficos`, `carrossel`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Entregue o conceito técnico e diga quem vai ler e em que canal.
2. Escolha o formato (divisão de tela, educativo, curiosidade, lista, notícia ou cômico) ou peça sugestão.
3. Confira o aceite: a versão simples não pode falsificar o fato.
4. Revise o humor e a ética antes de publicar.

## Exemplo

**Pedido ao agente:**

> Explica 'cookie de terceiros' para donos de pequenas lojas em Portugal, em formato mito e fato.

**O que você recebe:**

Roteiro de divisão de tela com 3 pares mito e fato, gancho de abertura, versão em uma frase para leigo, ressalva técnica mantida (nem todo navegador bloqueia da mesma forma) e checagem das óticas de leigo, especialista e cético.

## O que vem no repositório

```
SKILL.md
references/
  exemplo-e-aceite.md
  formatos.md
  humor-e-etica.md
  interface.md
  oticas-e-cenarios.md
  pontes-e-ganchos.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-simplificacao-tecnica
cd skill-simplificacao-tecnica
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `simplificacao-tecnica` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`carrossel`](https://github.com/clubmartech/skill-carrossel)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`ganchos-de-video`](https://github.com/clubmartech/skill-ganchos-de-video)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`roteiro-motion-design`](https://github.com/clubmartech/skill-roteiro-motion-design)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
