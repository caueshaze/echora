# Echora

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white) ![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) [![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

**Feedback para compreender e melhorar a experiência educacional.**

[Aplicação](https://echora.caueti.com) · [Modelo de sentimento](https://github.com/caueshaze/bertimbau-onnx-pipeline) · [Implantação e operação](docs/DEPLOYMENT.md)

## Sobre

O Echora é uma plataforma de feedback acadêmico que reúne relatos textuais, análise de sentimento e ferramentas de apoio à interpretação. Seu objetivo é ajudar estudantes, professores e gestores a compreender percepções sobre o ambiente educacional e identificar oportunidades de melhoria.

O projeto tem origem acadêmica e está em desenvolvimento. Seus resultados analíticos apoiam a leitura humana: não substituem avaliação contextual nem devem fundamentar decisões automáticas sobre pessoas.

## Funcionalidades

- **Feedback acadêmico:** envio e consulta de relatos sobre pessoas, turmas e disciplinas, conforme o papel e as associações do usuário.
- **Análise de sentimento:** classificação de relatos como positivos, neutros ou negativos, com mecanismo local ou integração remota configurável e alternativa heurística.
- **Painel de gestão:** consulta de feedbacks, indicadores agregados e alertas, respeitando os filtros e permissões implementados.
- **Maya:** geração de resumos e perguntas contextualizadas sobre análises, com histórico e controle de uso.
- **Gestão acadêmica:** administração de usuários, instituições, turmas, disciplinas e atribuições docentes.
- **Privacidade e segurança:** criptografia de conteúdo, sessões revogáveis, controles de acesso e proteção da identidade em feedbacks anônimos.

## Maya e análise de sentimento

A Maya auxilia na leitura dos relatos e na interpretação de resultados. A configuração padrão utiliza um serviço compatível com a API da OpenAI; existe também um caminho local alternativo para geração de resumos. O recurso de perguntas depende da configuração e disponibilidade do provedor compatível.

Para sentimento, o projeto oferece inferência ONNX local e integração remota configurável. Na ausência ou falha do mecanismo disponível, utiliza uma heurística. O [pipeline BERTimbau ONNX](https://github.com/caueshaze/bertimbau-onnx-pipeline) é um projeto complementar para treinamento e exportação de artefatos compatíveis. A classificação automática e os resumos podem conter erros e exigem interpretação humana.

## Arquitetura

| Camada | Tecnologias e responsabilidades |
| --- | --- |
| Interface | React, TypeScript, Vite e Tailwind CSS |
| API e domínio | Python, FastAPI, Pydantic e SQLAlchemy |
| Persistência | SQLite para desenvolvimento; PostgreSQL e Alembic na configuração de implantação |
| Análise | ONNX Runtime, integração remota de sentimento e provedor de geração de texto configurável |
| Infraestrutura | Docker Compose, Redis e Caddy nas configurações de implantação |

A presença de configurações e scripts no repositório não demonstra, por si só, o estado de qualquer instalação em operação.

## Segurança e privacidade

O código inclui mecanismos de criptografia de feedbacks e conteúdo da Maya, autenticação com sessões revogáveis e rotação de refresh tokens, controle de acesso por papel e escopo, limitação de requisições e auditoria administrativa. Há um fluxo específico de identificação excepcional de autoria anônima com permissões separadas, aprovação por outra pessoa, validade limitada e uso único.

As ferramentas de implantação incluem backup PostgreSQL criptografado e procedimento de restauração isolada. Sua existência não substitui a validação da configuração, dos privilégios e da recuperação no ambiente utilizado.

A ocultação de identificadores diretos não garante anonimato absoluto: o próprio conteúdo do relato e seu contexto podem permitir identificação indireta. Integrações externas, quando habilitadas, exigem atenção à configuração e aos dados enviados.

## Estrutura do repositório

```text
echora/
├── backend/       # API, domínio, persistência e testes
├── frontend/      # Aplicação web React
├── migrations/    # Migrações Alembic
├── deploy/        # Configurações de implantação e backup
├── scripts/       # Ferramentas administrativas e operacionais
├── models/        # Diretório para artefatos de modelos
└── docs/          # Documentação complementar
```

## Desenvolvimento local

### Pré-requisitos

- Python 3.12 ou superior e suporte a ambientes virtuais.
- Node.js 20 ou superior e npm 9 ou superior.
- Acesso a um provedor de geração de texto, caso queira exercitar resumos com a configuração padrão. A execução local da interface e da API não exige uma chamada ao provedor na inicialização.

### 1. Obter o código e instalar o backend

```bash
git clone https://github.com/caueshaze/echora.git
cd echora
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

No Windows, ative o ambiente virtual com `.venv\Scripts\activate` no prompt de comando ou `.venv\Scripts\Activate.ps1` no PowerShell.

### 2. Configurar o ambiente

Use `.env.dev.example` como referência para um arquivo `.env.dev` local. Se já existir um arquivo de configuração, revise-o antes de alterá-lo. O exemplo utiliza SQLite e valores de desenvolvimento; não use suas chaves de exemplo em produção nem publique credenciais.

```bash
cp .env.dev.example .env.dev
```

Revise `SECRET_KEY`, `DATABASE_URL`, origens CORS e os parâmetros de modelos. Para usar a Maya com o provedor padrão, configure `OPENAI_API_KEY`; a geração de resumos e perguntas pode transmitir dados ao provedor e gerar custos. A configuração `SENTIMENT_MODEL_PATH` aponta para `models/model.onnx` no exemplo. O modelo ONNX e seus arquivos de tokenização precisam ser obtidos separadamente quando essa opção for utilizada; sem um modelo ou serviço disponível, a classificação recorre à heurística.

### 3. Iniciar API e interface

```bash
uvicorn backend.app.main:app --reload
```

A documentação interativa da API fica em [localhost:8000/docs](http://localhost:8000/docs). Em outro terminal:

```bash
cd frontend
npm ci
npm run dev
```

A interface de desenvolvimento fica em [localhost:5173](http://localhost:5173). Para login, é necessária uma conta provisionada no banco correspondente. O utilitário `scripts/bootstrap_admin.py` provisiona o primeiro administrador em PostgreSQL mediante conexão de operador e senha interativa; confira seus requisitos e o ambiente antes de executá-lo.

### Verificações

O frontend oferece testes com `npm test` e compilação com `npm run build`, executados no diretório `frontend/`. Os testes do backend estão em `backend/tests/`; alguns exigem PostgreSQL, Redis ou infraestrutura descartável específica e podem ser ignorados quando esses ambientes não estão configurados. Execute-os somente com banco de teste isolado, configurações próprias de teste e integrações externas simuladas. Testes locais não certificam implantação ou recuperação de dados.

## Implantação e operação

Consulte [implantação e operação](docs/DEPLOYMENT.md) para as orientações existentes sobre infraestrutura, backups e o corte HMAC da Maya. Ajustes em bancos e ambientes operacionais exigem planejamento e validação próprios.

## Estado e origem

O Echora está em desenvolvimento, com revisão contínua de arquitetura, privacidade e validação. O projeto tem origem acadêmica na área de Gestão da Tecnologia da Informação e busca aplicar engenharia de software e processamento de linguagem ao contexto educacional.

Desenvolvido pela equipe Echora. [Cauê no GitHub](https://github.com/caueshaze).

## Licença

Distribuído sob a [Licença MIT](LICENSE).
