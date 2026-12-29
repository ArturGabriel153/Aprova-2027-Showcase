![Aprova 2027](preview.jpg)

# Aprova 2027

**Do edital à prova, um plano de estudos que se ajusta.**

No ar. [Ver a página](https://arturgabriel153.github.io/Aprova-2027-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

Quem estuda para concurso perde tempo procurando edital, montando planilha de horários e refazendo tudo quando atrasa dois dias.

## A solução

A plataforma acompanha editais em fontes públicas, separa os assuntos e monta a agenda. Quando a pessoa atrasa, o plano se reorganiza sozinho.

| 80 | 2 |
|:---:|:---:|
| bancas no catálogo | provedores de IA |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/01.jpg" alt="Mapa de concursos">

*Mapa de concursos*

<img src="imagens/02.jpg" alt="Início, com o que estudar agora">

*Início, com o que estudar agora*

<img src="imagens/03.jpg" alt="Plano da semana">

*Plano da semana*

<img src="imagens/04.jpg" alt="Diagnóstico inicial">

*Diagnóstico inicial*

<img src="imagens/05.jpg" alt="Revisões do dia">

*Revisões do dia*

<img src="imagens/06.jpg" alt="Tela de entrada">

*Tela de entrada*

## O que ele faz

- **Mapa de concursos.** O Brasil inteiro, com aproximação por estado e cidade.
- **Plano que se ajusta.** Dia, semana, mês e ano, com reorganização depois do atraso.
- **Testes com IA.** Questões por assunto, com a correção comentada.
- **Revisão espaçada.** Intervalos que encurtam quando a pessoa erra.
- **Desempenho.** Domínio de cada assunto e evolução.
- **Mais de um concurso.** Assunto em comum é estudado uma vez só.

## O caminho

```mermaid
flowchart LR
    e0["Escolhe o concurso"] --> e1
    e1["Assuntos separados"] --> e2
    e2["Plano montado"] --> e3
    e3["Teste e revisão"] --> e4
    e4["Domínio medido"]
```

## Decisões de projeto

### IA com reserva

Se o provedor principal falha ou estoura a cota, outro assume sem a pessoa perceber.

### Mapa desenhado em casa

SVG próprio com a malha do IBGE, sem serviço de mapa pago nem rastreador.

### Na dúvida, sem lugar

Quando o edital não diz a cidade com clareza, ele aparece como "sem estado definido" em vez de num ponto inventado.

## Tecnologias

Next.js, TypeScript, PostgreSQL, Gemini, Groq, PWA, Docker.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
