# Site de clínica médica

Site de quatro páginas para uma clínica **fictícia**: apresentação, sobre a clínica, horários com preços e contato com mapa e formulário. Mostra como uma clínica pequena organiza na web o que o paciente mais procura: quando atende, quanto custa e onde fica.

**Veja no ar:** <https://jocile.github.io/webdesigne-clinica/>

## Como executar

Não precisa instalar nada. Baixe o repositório e abra o `index.html` no navegador:

```bash
git clone https://github.com/jocile/webdesigne-clinica.git
```

## Tecnologias e decisões

- HTML e CSS puros, sem framework e sem JavaScript.
- Um único arquivo de estilos, `base.css`, para as quatro páginas.
- Menu lateral e conteúdo lado a lado com **Flexbox**.
- O formulário é só visual: não envia mensagem.
- O layout foi feito para computador e ainda não se adapta ao celular.

## Exercícios sugeridos

1. **Celular:** com uma `@media (max-width: 600px)`, ponha o menu acima do conteúdo. Pronto quando nenhuma das quatro páginas tiver rolagem horizontal em 390 px de largura.
2. **Caça aos defeitos:** volte à primeira versão, com `git switch --detach 3b95946`. Nela, o botão "Marque seu atendimento!" não leva ao contato. Ache o motivo e corrija.
3. **Acessibilidade:** ligue cada `label` ao seu campo e descreva as imagens que estão sem `alt`, também na primeira versão.

## Origem

Desafio do módulo "HTML I - Conceitos Básicos", da trilha HTML da DIO.

**Crédito:** o site partiu de código pronto, do curso ou de outra pessoa, e não foi escrito do zero por mim. O nome de quem escreveu o original não foi encontrado; se for você, abra uma issue para receber o crédito.
