# 🛡️ Identificação de Ameaças e Vulnerabilidades — LifeSync

## 1. Introdução

Este documento identifica, para cada ativo do inventário do **LifeSync**, o que pode dar errado (**ameaças**) e quais fragilidades poderiam permitir que isso aconteça (**vulnerabilidades**). Ele dá continuidade ao Inventário de Ativos (`inventario-ativos.md`) e serve de base direta para a construção da matriz de riscos.

> ⚠️ **Atenção:** Os itens listados abaixo representam riscos potenciais a investigar, e não falhas confirmadas no LifeSync. Como o sistema ainda está em fase de planejamento e documentação, as vulnerabilidades descrevem fragilidades que podem surgir caso as medidas preventivas não sejam adotadas.

---

## 2. Conceitos Fundamentais

* **Ameaça:** Algo que pode causar dano ao sistema ou às informações.
* **Vulnerabilidade:** Falha ou fragilidade que pode ser explorada por uma ameaça.
* **Impacto:** Consequência para o projeto ou para os usuários caso a ameaça se concretize. Entre parênteses, indica-se a propriedade da segurança da informação afetada:
  * **C** — Confidencialidade
  * **I** — Integridade
  * **D** — Disponibilidade

---

## 3. Identificação por Ativo

### 3.1. Ativos de Informação

| ID | Ativo | Ameaça | Vulnerabilidade | Possível Impacto | Medidas Preventivas Sugeridas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A01** | Dados cadastrais dos usuários | Vazamento de dados pessoais | Dados armazenados sem criptografia e acessos além do necessário | Exposição de nome, e-mail e CPF; fraude de identidade; descumprimento da LGPD **(C)** | Criptografar dados em repouso, coletar apenas o necessário, aplicar o princípio do menor privilégio e definir política de privacidade |
| **A02** | Dados financeiros | Acesso não autorizado | Autenticação insuficiente e falta de controle de acesso por usuário | Exposição de receitas, despesas e saldos; perda de confiança dos usuários **(C)** | Autenticação forte, autorização por usuário em toda consulta, criptografia e registro de acessos |
| **A02** | Dados financeiros | Alteração indevida de registros | Ausência de validação de integridade e de trilha de auditoria | Informações financeiras incorretas, decisões baseadas em dados adulterados **(I)** | Validação no servidor, logs de alterações e controle de versões dos registros |
| **A03** | Dados de rotina e compromissos | Exposição da rotina pessoal | Compartilhamento sem permissões granulares e dados visíveis a terceiros | Revelação de hábitos e horários, risco à privacidade e à segurança pessoal **(C)** | Privacidade como padrão (*privacy by default*), permissões de compartilhamento e revisão de acessos |
| **A04** | Credenciais e senhas | Roubo de senhas | Ausência de autenticação multifator (MFA) | Tomada de contas e acesso a todos os dados do usuário **(C, I)** | Oferecer MFA, alertas de login suspeito e orientação sobre senhas seguras |
| **A04** | Credenciais e senhas | Ataque de força bruta ou *credential stuffing* | Ausência de limite de tentativas e política de senha fraca | Contas comprometidas em massa **(C)** | Bloqueio temporário após tentativas, política de senha mínima e verificação contra senhas vazadas |
| **A04** | Credenciais e senhas | Exposição de senhas armazenadas | Uso de *hash* fraco ou sem *salt*, ou senhas em texto puro | Reutilização das senhas em outros serviços após um vazamento **(C)** | *Hash* seguro com *salt* (bcrypt, Argon2 ou similar) e nunca registrar senhas em logs |
| **A05** | Logs de acesso e auditoria | Adulteração ou apagamento de logs | Logs sem proteção de escrita e sem retenção definida | Impossibilidade de investigar incidentes **(I)** | Armazenamento separado, acesso restrito, retenção definida e cópia dos logs |
| **A05** | Logs de acesso e auditoria | Vazamento de dados sensíveis pelos logs | Registro de senhas, tokens ou dados financeiros nos logs | Exposição indireta de informações confidenciais **(C)** | Mascarar dados sensíveis nos logs e revisar o que é registrado |

---

### 3.2. Ativos de Software

| ID | Ativo | Ameaça | Vulnerabilidade | Possível Impacto | Medidas Preventivas Sugeridas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A06** | Aplicação web/mobile (front-end) | Ataque de XSS (injeção de scripts) | Saída de dados sem tratamento e sem política de segurança de conteúdo | Roubo de sessão e execução de ações em nome do usuário **(C, I)** | Sanitizar e escapar dados exibidos e configurar *Content Security Policy* (CSP) |
| **A06** | Aplicação web/mobile (front-end) | Comprometimento por bibliotecas de terceiros | Dependências desatualizadas ou sem verificação | Execução de código malicioso no navegador do usuário **(C, I, D)** | Atualizar dependências, usar verificação automática de vulnerabilidades e travar versões |
| **A07** | API/back-end | Ataque de injeção | Validação insuficiente de entradas | Leitura ou alteração indevida de dados, execução de comandos **(C, I)** | Validar e sanitizar entradas no servidor e usar consultas parametrizadas |
| **A07** | API/back-end | Acesso aos dados de outro usuário | Falta de verificação de autorização em cada recurso solicitado | Exposição de dados pessoais e financeiros entre usuários **(C)** | Verificar o dono do recurso em toda requisição e testar acessos indevidos |
| **A07** | API/back-end | Negação de serviço (DoS) | Ausência de limite de requisições (*rate limiting*) | Sistema indisponível para os usuários **(D)** | Limitar requisições por usuário e IP e monitorar picos de tráfego |
| **A07** | API/back-end | Interceptação de dados em trânsito | Comunicação sem HTTPS ou com configuração fraca | Captura de credenciais e dados financeiros na rede **(C)** | HTTPS obrigatório (TLS atualizado) e cabeçalhos de segurança |
| **A08** | Banco de dados | Vazamento de informações | Falta de controle de acesso e credenciais padrão ou compartilhadas | Exposição de todos os dados armazenados **(C)** | Contas separadas por função, senhas fortes, acesso restrito à rede interna e criptografia |
| **A08** | Banco de dados | Injeção de SQL (*SQL Injection*) | Consultas montadas com concatenação de texto | Leitura, alteração ou exclusão de dados **(C, I, D)** | Consultas parametrizadas e permissões mínimas para o usuário da aplicação |
| **A09** | Repositório GitHub | Exposição de informações | Repositório ou arquivos com permissões inadequadas | Acesso indevido ao código e aos documentos do projeto **(C)** | Revisar permissões, usar repositório privado quando necessário e ativar 2FA para os membros |
| **A09** | Repositório GitHub | Vazamento de segredos | Chaves, senhas ou arquivos de configuração publicados em *commits* | Uso indevido de serviços e acesso ao banco de dados **(C)** | Nunca versionar segredos, usar `.gitignore`, variáveis de ambiente e revogar chaves expostas |
| **A09** | Repositório GitHub | Alteração ou exclusão indevida de arquivos | Ausência de proteção da *branch* principal e de revisão de alterações | Perda de trabalho ou inserção de código malicioso **(I, D)** | Proteger a *branch* `main`, exigir revisão (*Pull Requests*) e manter histórico de *commits* |

---

### 3.3. Ativos de Infraestrutura

| ID | Ativo | Ameaça | Vulnerabilidade | Possível Impacto | Medidas Preventivas Sugeridas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A10** | Servidor/hospedagem em nuvem | Acesso indevido ao servidor | Configuração incorreta (portas abertas, painel sem MFA, permissões amplas) | Controle do ambiente e acesso a todos os dados **(C, I, D)** | Fechar portas desnecessárias, exigir MFA no painel e fazer revisão periódica de configurações |
| **A10** | Servidor/hospedagem em nuvem | Indisponibilidade do serviço | Sem atualizações de segurança e sem redundância | Usuários sem acesso ao LifeSync **(D)** | Aplicar atualizações, monitorar o serviço e definir plano de recuperação |
| **A11** | Backups | Acesso indevido às cópias | Backups sem criptografia e com acesso amplo | Vazamento equivalente ao do banco de dados **(C)** | Criptografar backups e restringir acesso |
| **A11** | Backups | Perda de dados ou *ransomware* | Backup no mesmo ambiente dos dados e sem teste de restauração | Impossibilidade de recuperar informações **(I, D)** | Cópias em local separado, rotina automática e teste periódico de restauração |
| **A12** | Notebooks e dispositivos da equipe | Perda, roubo ou infecção por malware | Disco sem criptografia, sem antivírus e sem bloqueio de tela | Acesso a código, credenciais e documentos do projeto **(C, I)** | Criptografia de disco, antivírus atualizado, bloqueio automático e senhas fortes |

---

### 3.4. Serviços, Pessoas e Documentos

| ID | Ativo | Ameaça | Vulnerabilidade | Possível Impacto | Medidas Preventivas Sugeridas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A13** | Serviço de autenticação (login, 2FA) | Sequestro de sessão | Tokens sem expiração e cookies sem proteção | Invasor assume a conta autenticada **(C, I)** | Expiração de sessão, cookies com flags `HttpOnly` e `Secure` e renovação de token |
| **A13** | Serviço de autenticação (login, 2FA) | *Phishing* ou engano do usuário | Falta de MFA e de avisos de segurança | Roubo de credenciais **(C)** | MFA, notificações de novos acessos e orientação ao usuário |
| **A13** | Serviço de autenticação (login, 2FA) | Abuso da recuperação de senha | Fluxo de redefinição sem verificação adequada | Tomada de conta **(C, I)** | Links de uso único com prazo curto e confirmação por canal seguro |
| **A14** | Integração com bancos/Open Finance (se houver) | Falha ou vazamento em serviço de terceiros | Dependência externa sem avaliação de segurança | Exposição de dados bancários dos usuários **(C)** | Avaliar fornecedores, limitar dados compartilhados e definir plano para falhas de terceiros |
| **A14** | Integração com bancos/Open Finance (se houver) | Uso indevido de tokens de integração | Tokens armazenados sem proteção e com permissões excessivas | Acesso a contas bancárias **(C, I)** | Guardar tokens criptografados, usar escopo mínimo e permitir revogação |
| **A15** | Equipe de desenvolvimento | Engenharia social e *phishing* | Falta de conscientização e de treinamento | Acesso indevido a contas e ao repositório **(C, I)** | Treinamento básico de segurança, MFA e verificação de pedidos suspeitos |
| **A15** | Equipe de desenvolvimento | Dependência de poucas pessoas ou acessos mantidos após saída | Conhecimento concentrado, contas compartilhadas e acessos sem revisão | Atrasos no projeto e acessos indevidos **(D, C)** | Documentar processos, usar contas individuais e fazer revisão periódica de permissões |
| **A16** | Termos de uso e política de privacidade | Não conformidade com a LGPD | Documentos desatualizados ou que não refletem o tratamento real dos dados | Sanções, perda de confiança e questionamentos dos usuários **(I)** | Revisar os documentos a cada mudança relevante e alinhá-los à LGPD |

---

## 4. Observações

* Esta lista é preliminar e deve ser revisada pela equipe de **Segurança da Informação** e validada pelo aprovador da área.
* Novos ativos ou mudanças na arquitetura do LifeSync podem exigir o mapeamento de novas ameaças e vulnerabilidades.
* As ameaças levantadas seguem frameworks e referências reconhecidas, como **OWASP Top 10**, **ISO/IEC 27001 e 27002**, **NIST Cybersecurity Framework** e a **LGPD**, que serão devidamente citadas na pesquisa de segurança (`fontes.md`).

---

## 5. Próximos Passos

* [ ] Revisar e complementar esta lista com a equipe.
* [ ] Estimar probabilidade e impacto de cada ameaça para montar a **Matriz de Riscos** (08/11 a 15/11).
* [ ] Priorizar os riscos e definir controles e políticas de segurança.
* [ ] Utilizar os resultados obtidos na elaboração do **Plano de Resposta a Incidentes**.