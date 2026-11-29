# BetShow

Plataforma de apostas esportivas para torcedores que acompanham a Copa do Mundo de 2026 e outros campeonatos.

🌐 **Site:** [https://betshow-score.vercel.app/](https://betshow-score.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/BetShow](https://github.com/JorgeRamalho/BetShow)

## Sobre

O BetShow junta a vitrine do site — odds, calendário de jogos e promoções da Copa — com cadastro validado por CPF e uma API para conta, depósito e apostas. O apostador acompanha saldo e histórico em um painel; a operação vê o financeiro, as apostas e os usuários em outro.

## Funcionalidades

- Página inicial com carrossel de esportes, banner da Copa do Mundo de 2026, ofertas de bônus e cashback, odds, calendário de jogos e arena de modalidades
- Cadastro em cinco etapas, com validação de CPF, maioridade, e-mail, telefone e senha, e pagamento por PIX ou cartão
- Acesso à conta, depósito e painel do apostador com saldo, estatísticas, apostas e transações
- Painel administrativo com resumo financeiro, apostas da plataforma e lista de usuários
- Páginas de termos de uso, privacidade, cookies e jogo responsável, tema claro ou escuro e aviso de cookies
- API para autenticação, mercados, apostas e pagamentos

## Tecnologias

- HTML, CSS e JavaScript
- React 19 e TypeScript
- Vite e React Router
- PWA com vite-plugin-pwa
- Node.js e Express
- PostgreSQL
- Docker Compose

## Como executar

```bash
git clone https://github.com/JorgeRamalho/BetShow.git
cd BetShow
npm install
npm run dev
```

O aplicativo abre em `http://localhost:5173`. Não abra o `index.html` com duplo clique: o Vite é quem serve o site.

Para a conta, o depósito e os painéis, suba a API e o PostgreSQL na raiz do repositório:

```bash
npm run docker:up
```

A API fica em `http://localhost:4000`. No computador local, o front-end já usa essa porta.

## Estrutura do projeto

A documentação complementar está em [`docs/`](docs/00-INDEX.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Front-end em React |
| `backend/` | API em Node.js |
| `public/` | Arquivos estáticos |
| `docs/` | Documentação extra |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
