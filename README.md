![Lucas Pinheiro — Desenvolvedor full-stack](./assets/lucas-pinheiro.svg)

<p align="center">
  <a href="https://lucasportfolio-gamma.vercel.app/">Portfólio</a> ·
  <a href="https://www.linkedin.com/in/lucas-f-n-pinheiro">LinkedIn</a> ·
  <a href="mailto:lucaspinheiro863@gmail.com">E-mail</a>
</p>

Sou desenvolvedor full-stack e fundador da **[Nexotiva](https://nexotiva.com.br/)**. Trabalho com planejamento industrial em Dourados (MS) e curso Engenharia de Software.

Desenvolvo o **[Nexotiva Hub](https://nexotiva.com.br/projetos/nexotiva-hub)** com Nuxt, FastAPI e PostgreSQL. Cada empresa escolhe os módulos que usa e define quem pode acessá-los. No **NexoDocs**, por exemplo, a equipe acompanha as revisões de um documento até a aprovação.

## NexoTarget · Código aberto

**Dois bancos se chamam `app`. Qual deles vai receber a migração?**

Sou o mantenedor principal do **[NexoTarget](https://github.com/nexotiva/nexotarget)**. A CLI e o SDK em TypeScript verificam se o banco conectado corresponde ao destino registrado para a operação.

Na [demonstração offline](https://github.com/nexotiva/nexotarget/blob/main/examples/wrong-database.mjs), a migração é para homologação. A verificação retorna `ALLOW` para o banco esperado e `DENY` se a conexão apontar para produção. Nenhuma migração é executada.

[Como testar a versão alfa](https://github.com/nexotiva/nexotarget#quickstart) · [Como surgiu o projeto](https://github.com/nexotiva/nexotarget/blob/main/docs/STORY.md)

## Projetos por dentro

**[Central de Solicitações](https://github.com/einelucas/sistema-de-chamados)** · Python, FastAPI e Nuxt<br>
Em um dos [testes de SLA](https://github.com/einelucas/sistema-de-chamados/blob/main/backend/tests/test_nexotiva_sla_regression.py), um chamado chega no fim da sexta-feira com prazo de duas horas úteis. Como a segunda-feira é feriado, o prazo vence na terça.

**[GPT Wrapped](https://github.com/einelucas/gpt-wrapped)** · Vue, Canvas e WebCodecs<br>
Transforma o histórico do ChatGPT em uma retrospectiva em vídeo. Um [Web Worker](https://github.com/einelucas/gpt-wrapped/blob/main/src/import.worker.js) lê o arquivo em partes, sem enviar as conversas a um servidor. [Experimente com dados fictícios](https://gpt-wrapped-kohl.vercel.app/).

**[Refúgio das Flores](https://github.com/einelucas/refugiodasflorescatalogo)** · Next.js, Prisma e PostgreSQL<br>
O cliente informa o CEP e recebe uma [cotação de frete](https://github.com/einelucas/refugiodasflorescatalogo/blob/main/app/api/calcular-frete/route.ts) com base no peso e nas dimensões que o ateliê cadastrou. O pedido segue para o WhatsApp.

**[SmartPlate AI](https://github.com/einelucas/smartplate-ai)** · Next.js, OpenRouter e Stripe<br>
Gera cardápios semanais e listas de compras a partir das preferências de cada pessoa. Os [webhooks da Stripe](https://github.com/einelucas/smartplate-ai/blob/main/app/api/stripe-webhook/route.ts) atualizam o acesso conforme o status da assinatura.

**[Café do Poeta](https://nexotiva.com.br/projetos/cafe-do-poeta)** · Nuxt, Vue e PostgreSQL<br>
O pedido feito no tablet da mesa aparece em tempo real na cozinha. A equipe registra as etapas do preparo e o caixa acompanha o total da comanda.

## Tecnologias que uso

<img src="https://skillicons.dev/icons?i=ts,vue,nuxt,react,nextjs,nodejs,python,fastapi,postgres,prisma,docker,githubactions,figma&amp;theme=dark" width="580" alt="TypeScript, Vue, Nuxt, React, Next.js, Node.js, Python, FastAPI, PostgreSQL, Prisma, Docker, GitHub Actions e Figma" />

Estou aberto a oportunidades remotas e a colaborações em projetos de código aberto. [Vamos conversar?](mailto:lucaspinheiro863@gmail.com)
