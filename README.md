# Prospex
O sistema será utilizado para enviar de 75 a 100 e-mails altamente personalizados por semana (15 a 20 por dia útil), operado diariamente por um profissional offshore, com uma etapa obrigatória de aprovação humana antes de cada envio.

---

### Os componentes principais incluem:

* Gerenciamento de leads com deduplicação e verificação de e-mails
* Motor de pesquisa empresarial baseado em IA, gerando resumos documentados e com fontes (Claude ou OpenAI)
* Fila de revisão com aprovação humana antes de cada envio — nenhum e-mail será enviado sem revisão
* Envio direto via API do Gmail utilizando 1 ou 2 caixas de entrada, distribuído aleatoriamente ao longo do horário comercial, com limite rígido de 15 envios por dia por caixa postal
* Captura de respostas, classificação via LLM e tratamento automatizado de supressões e e-mails rejeitados (bounces)
* Sequências de follow-up com 3 a 5 contatos ao longo de 2 a 4 semanas, incluindo lógica condicional para respostas automáticas de ausência (OOO), indicações e respostas positivas
* Relatório mensal de otimização baseado em IA para aprendizado qualitativo

---

### Tecnologias

* Python/FastAPI ou Node.js/Next.js + PostgreSQL (abertos à sua recomendação)
* Integrações:

  * API do Gmail (OAuth 2.0)
  * Anthropic Claude ou OpenAI
  * API de busca na web
  * Serviço de verificação de e-mails com cobrança por uso


