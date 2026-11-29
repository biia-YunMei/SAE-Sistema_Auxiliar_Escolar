<div align="center">

# SAE — Sistema Auxiliar Escolar

### Organização escolar por tarefas, comunicados e WhatsApp

![C11](https://img.shields.io/badge/back--end-C11-A8B9CC?logo=c&logoColor=white)
![SQLite](https://img.shields.io/badge/banco-SQLite-003B57?logo=sqlite&logoColor=white)
![API](https://img.shields.io/badge/API-HTTP%2FJSON-0B7285)
![Status](https://img.shields.io/badge/status-projeto%20conclu%C3%ADdo-2F9E44)

[Começar](#começar) · [Recursos](#recursos) · [WhatsApp](#whatsapp) · [Comandos](#comandos-principais) · [Documentação](#documentação)

</div>

---

## Sobre o projeto

O SAE é um sistema para apoiar a comunicação entre coordenação, professores e alunos. O back-end é escrito em C11, expõe uma API HTTP/JSON, guarda os dados em SQLite e integra-se ao painel web desta pasta.

A coordenação administra usuários, turmas e comunicados. Professores podem cadastrar tarefas e comunicados pelo site ou WhatsApp. A IA pode usar Gemini 3.8 Flash com chave armazenada somente na configuração local do back-end. A integração de mensagens usa a API escolar configurada; não requer aplicativo, webhook ou credenciais da Meta.

## Recursos

| Área | Disponível atualmente |
| --- | --- |
| Coordenação | Administra usuários, professores, alunos, turmas e comunicados. |
| Professores | Gerenciam tarefas e comunicados autorizados pelo painel ou WhatsApp; confirmam publicações antes de gravá-las. |
| Alunos | Consultam atividades e avisos pelo fluxo de mensagens, sem acesso administrativo ao site. |
| Acesso | Login por telefone e senha; autorização validada no servidor. Sessões permanecem em memória até expirar ou o servidor reiniciar. |
| SQLite | Migrações idempotentes, chaves estrangeiras e consultas parametrizadas. O banco principal fica em `data/school.db`. |
| WhatsApp | Robô consulta a inbox a cada 20 segundos quando as configurações de API e IA estão disponíveis. Filtra mensagens e responde citando o ID recebido. |
| Vínculo do professor | Professor vincula ou desvincula sua conta pelo painel ou terminal. Códigos temporários são de uso único. |
| IA | Interpreta mensagens de professores e ajuda alunos como tutora, com validação e confirmação no back-end. Usa Gemini quando configurado. |
| Privacidade | A API escolar fornece `from_ref` pseudônimo, não o telefone do remetente; não permite iniciar conversa com números arbitrários. |
| Segurança | Permissões por perfil, SQL parametrizado, validação de entrada, senha protegida e limite de tentativas de login. |
| Plataformas | Compilação com GCC/Clang em Linux e MSYS2 UCRT64 no Windows; ambiente Nix disponível. |

## Estrutura

```text
SAE-Sistema_Auxiliar_Escolar/
├── Front-end/                       # Painel HTML, CSS e JavaScript
├── include/                         # Interfaces públicas em C
├── src/                             # API, CLI e regras de negócio em C
├── testes/                          # Testes automatizados
├── docs/                            # Manuais e configuração
├── data/                            # Banco SQLite e cursor local
├── Makefile                         # Compilação e instalação do comando sae
├── .env.example                     # Modelo de configuração local
├── README.md
└── README_BACKEND.md                # Detalhes técnicos do back-end
```

## Começar

O servidor deve ficar aberto em um terminal. Os comandos administrativos são executados em outro terminal.

### Windows com MSYS2

Use o terminal **UCRT64**:

```bash
cd "/c/SAE-Sistema_Auxiliar_Escolar"
make
sae servidor
```

O `make` compila e atualiza o comando `sae`. Caso seja a primeira instalação e o terminal não encontre o comando, execute uma vez:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Ubuntu, Debian, Mint e Pop!_OS

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libsqlite3-dev libcurl4-openssl-dev libssl-dev

cd SAE-Sistema_Auxiliar_Escolar
make
sae servidor
```

### Arch Linux e derivados

```bash
sudo pacman -S --needed base-devel pkgconf sqlite curl openssl
cd SAE-Sistema_Auxiliar_Escolar
make
sae servidor
```

### NixOS

```bash
cd SAE-Sistema_Auxiliar_Escolar
nix develop
make
sae servidor
```

## Primeiro acesso

Em uma instalação nova, copie `.env.example` para `.env` na raiz do repositório e defina `SAE_BOOTSTRAP_KEY` com pelo menos 32 caracteres. Não publique nem compartilhe esse arquivo. Se você já tinha `.env` no caminho antigo, não o substitua pelo modelo vazio: o servidor ainda lê a configuração antiga enquanto não houver `.env` na raiz. Depois, mova seu arquivo para a raiz com `mv 'projeto de ciencias/school-system/.env' .env`.

Inicie o servidor e abra `http://127.0.0.1:8080/setup.html`. A página verifica se o cadastro inicial ainda está disponível e direciona para a criação do primeiro administrador. A chave de bootstrap é solicitada na página e removida da configuração após a criação do primeiro usuário.

Depois, entre no painel por `http://127.0.0.1:8080/` ou autentique-se pelo terminal:

```bash
sae login -p "+5566999999999"
```

O terminal solicita a senha sem exibi-la. Não passe senhas como argumentos. Para encerrar o acesso neste computador:

```bash
sae logout
```

O logout apaga o token salvo localmente e invalida a sessão no servidor. Para usar comandos protegidos novamente, faça login de novo.

## Comandos principais

| Objetivo | Comando |
| --- | --- |
| Ver toda a ajuda | `sae --help` |
| Iniciar o servidor | `sae servidor` |
| Entrar | `sae login -p TELEFONE` (a senha é solicitada sem aparecer na tela) |
| Sair | `sae logout` |
| Criar usuário | `sae usuario criar -n NOME -p TELEFONE -t COORD\|PROF\|STUD` |
| Listar usuários | `sae usuario listar` |
| Criar turma | `sae turma criar -n NOME -g SERIE -t MANHA\|TARDE\|NOITE\|INTEGRAL` |
| Listar turmas | `sae turma listar` |
| Vincular professor | `sae turma vincular -c ID_TURMA -u ID_USUARIO_PROF` |
| Vincular aluno | `sae aluno vincular -u ID_ALUNO -c ID_TURMA` |
| Criar tarefa | `sae tarefa criar -c ID_TURMA -u ID_PROF -m MATERIA -n TITULO -v AAAA-MM-DD [-d DESCRICAO]` |
| Listar tarefas | `sae tarefa listar -c ID_TURMA` |
| Vincular WhatsApp do professor | `sae whatsapp vincular` |
| Desvincular WhatsApp do professor | `sae whatsapp desvincular` |

Exemplo de criação de professor, turma e tarefa:

```bash
sae usuario criar -n "Ana" -p "+5566999999999" -t PROF
sae turma criar -n "1º Ano A" -g "1º Ano" -t MANHA
sae turma vincular -c 1 -u 2
sae tarefa criar -c 1 -u 1 -m "Matemática" -n "Exercícios da página 20" -v 2026-10-15
```

> `ID_USUARIO_PROF` é o ID mostrado em `sae usuario listar`. Já `ID_PROF`, na criação de tarefa, é o ID interno do professor. Consulte a API ou o banco caso seja necessário identificá-lo.

## WhatsApp

O SAE usa a API escolar configurada localmente. O fluxo não depende da Meta, de
webhook público ou de túnel. A chave `ESCOLA_API_KEY` fica somente no `.env` do
back-end; não a coloque no Git nem no front-end.

Com `ESCOLA_API_KEY` configurada, o worker consulta a inbox a cada 20 segundos.
Para responder automaticamente, a configuração de IA também precisa estar
disponível. O log informa se a tutoria automática iniciou ou por que foi
desativada. Consulte `sae escola whoami`, `sae escola inbox -l 5` e
`sae escola ref` para verificar a integração manualmente.

### Professores

1. O professor entra no painel local em `http://127.0.0.1:8080/professores.html`
   e, na aba **Visão geral**, seleciona **Vincular meu WhatsApp**. Também pode
   gerar o código com `sae whatsapp vincular` após fazer login.
2. Envia `VINCULAR <código>` ao WhatsApp do SAE dentro de 10 minutos.
3. Envia tarefa ou lembrete em texto. O sistema valida a turma e as permissões,
   apresenta uma prévia e só grava após a confirmação do professor.
4. Para desvincular, usa o botão **Desvincular WhatsApp** ou executa
   `sae whatsapp desvincular` com a própria sessão autenticada.

O desvínculo remove códigos e rascunhos pendentes; não apaga tarefas e avisos já
publicados. O código é de uso único e vale por 10 minutos.

### Alunos, privacidade e limites

- A API entrega `from_ref`, um identificador pseudônimo, e não o telefone real.
- O SAE responde a mensagens recebidas citando o ID da inbox. Não há envio para
  números arbitrários nem disparo em massa pela API atual.
- Mensagens são filtradas pela moderação e respostas geradas por IA são
  identificadas como tal.
- Áudios podem chegar transcritos pela API; os módulos locais de transcrição e
  imagem não incluem provedores próprios.
- O cursor de mensagens é salvo em `data/escola_api.cursor` por padrão.

## Desenvolvimento e qualidade

```bash
make            # Compila, executa os testes e atualiza o comando sae
make tests      # Compila e executa os testes
make debug      # Compila com símbolos de depuração
make sanitize   # Compila com AddressSanitizer e UBSan
make clean      # Remove arquivos gerados
```

## Documentação

- [Licença MIT](LICENSE)
- [Uso e permissões](docs/USO_E_PERMISSOES.md)
- [Manual de WhatsApp para professores](docs/MANUAL_WHATSAPP_PROFESSORES.md)
- [Configuração e portabilidade](docs/CONFIGURACAO_E_PORTABILIDADE.md)
- [Documentação detalhada do back-end](README_BACKEND.md)

## API e permissões

A API HTTP usa JSON. As rotas principais incluem:

| Recurso | Rotas | Acesso geral |
| --- | --- | --- |
| Sessão | `POST /api/auth`, `POST /api/auth/logout` | Login público; logout autenticado |
| Cadastro inicial | `POST /api/bootstrap` | Apenas enquanto o sistema ainda não tem o primeiro usuário |
| Usuários e professores | `/api/users`, `/api/teachers` | Administração pela coordenação |
| Alunos | `/api/students`, `/api/students/class` | Coordenação; vínculo conforme permissão da turma |
| Turmas | `/api/classes` | Coordenação administra; professores acessam suas turmas |
| Tarefas | `/api/tasks` | Coordenação e professores, respeitando propriedade e vínculo |
| Comunicados | `/api/notices` | Coordenação administra; professores e alunos consultam os permitidos |
| WhatsApp | `/api/whatsapp/teacher-link-code`, `/api/whatsapp/teacher-link` | Professor autenticado vincula ou remove o próprio vínculo |
| Histórico | `GET /api/messages` | Coordenação; professores veem mensagens das turmas vinculadas |

As permissões são verificadas no back-end. O aluno não tem login no painel e
suas consultas pelo WhatsApp são limitadas ao contexto disponível para sua
turma. Consulte o [guia de uso e permissões](docs/USO_E_PERMISSOES.md)
para detalhes.

## Banco e segurança

O SQLite usa migrações idempotentes, chaves estrangeiras e consultas
parametrizadas. O schema representa usuários e perfis, turmas, vínculos de
professores e alunos, tarefas, comunicados, mensagens e estado das conversas.
Senhas são armazenadas como hash com salt; tokens e credenciais não devem ser
incluídos no repositório. O servidor HTTP embutido não fornece TLS; implantações
acessíveis pela rede devem usar HTTPS por meio de um proxy.

## Testes disponíveis

`make tests` executa a suíte automatizada. Ela cobre validação, banco SQLite,
autenticação, permissões, turmas, operações de tarefas, rotas HTTP, fluxos de
WhatsApp e interpretação da IA. A disponibilidade de testes HTTP que abrem
sockets depende das permissões do ambiente.

## Estado e limites conhecidos

O escopo atual do SAE está concluído: painel, API C/SQLite, controle de acesso,
cadastro escolar, tarefas e comunicados, integração com IA e fluxos de WhatsApp
para professores e alunos estão documentados e integrados.

Alguns limites dependem dos serviços externos ou são escolhas da implantação:

- A API escolar não fornece o telefone real do remetente nem permite iniciar uma
  conversa arbitrária ou disparar mensagens em massa.
- Áudio e imagem dependem de dados já processados pela integração externa; o SAE
  não inclui provedores locais para esses recursos.
- As sessões ficam em memória e expiram ou são encerradas quando o servidor
  reinicia.
- O servidor HTTP embutido não oferece TLS. Para acesso fora do computador
  local, coloque-o atrás de um proxy HTTPS.
- O teste de integração que abre sockets precisa ser executado em um ambiente
  que permita conexões locais; ambientes restritos podem ignorá-lo.

---

<div align="center">
  Feito para aprender, organizar e aproximar a escola.
</div>
