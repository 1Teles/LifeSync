# Inventário de Ativos — LifeSync

## 1. Introdução

Este documento apresenta o inventário preliminar dos ativos relacionados ao projeto **LifeSync**, um sistema proposto para auxiliar na organização e no gerenciamento da vida pessoal e financeira dos usuários.

O inventário tem como objetivo identificar os principais recursos, informações e componentes que deverão ser protegidos durante o desenvolvimento e a futura utilização do sistema.

> *Nota:* Como o LifeSync ainda está em fase de planejamento e documentação, os ativos apresentados representam recursos previstos para o funcionamento da aplicação, e não necessariamente elementos já implementados.

---

## 2. Objetivos

* Identificar os principais ativos do projeto.
* Reconhecer quais informações precisam de proteção.
* Avaliar a importância de cada ativo para o funcionamento do sistema.
* Indicar medidas de segurança recomendadas.
* Contribuir para a identificação e análise de possíveis riscos.

---

## 3. Inventário de Ativos

O inventário completo foi consolidado a partir da planilha `LifeSync_Inventario_Ativos.xlsx`, armazenada no repositório do projeto. Nela, cada ativo recebe notas de **Confidencialidade (C)**, **Integridade (I)** e **Disponibilidade (D)**, de 1 a 3, e a criticidade é calculada pela soma dessas notas.

### 3.1. Tabela Detalhada de Ativos

| ID | Ativo | Tipo | C | I | D | Pontuação | Criticidade | Dono | Justificativa das notas | Ameaças associadas | Vulnerabilidades associadas |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| **A01** | Dados cadastrais dos usuários (nome, e-mail, CPF) | Informação | 3 | 3 | 2 | **8** | 🔴 **Alta** | — | — | — | — |
| **A02** | Dados financeiros (receitas, despesas, saldos, metas) | Informação | 3 | 3 | 2 | **8** | 🔴 **Alta** | — | — | — | — |
| **A03** | Dados de rotina e compromissos | Informação | 2 | 2 | 2 | **6** | 🟡 **Média** | — | — | — | — |
| **A04** | Credenciais e senhas (hash) | Informação | 3 | 3 | 3 | **9** | 🔴 **Alta** | — | — | — | — |
| **A05** | Logs de acesso e auditoria | Informação | 2 | 3 | 2 | **7** | 🟡 **Média** | — | — | — | — |
| **A06** | Aplicação web/mobile (front-end) | Software | 1 | 3 | 3 | **7** | 🟡 **Média** | — | — | — | — |
| **A07** | API/back-end | Software | 2 | 3 | 3 | **8** | 🔴 **Alta** | — | — | — | — |
| **A08** | Banco de dados | Software | 3 | 3 | 3 | **9** | 🔴 **Alta** | — | — | — | — |
| **A09** | Repositório GitHub (código e documentos) | Software | 2 | 3 | 2 | **7** | 🟡 **Média** | — | — | — | — |
| **A10** | Servidor/hospedagem em nuvem | Infraestrutura | 2 | 3 | 3 | **8** | 🔴 **Alta** | — | — | — | — |
| **A11** | Backups | Infraestrutura | 3 | 3 | 2 | **8** | 🔴 **Alta** | — | — | — | — |
| **A12** | Notebooks e dispositivos da equipe | Infraestrutura | 2 | 2 | 2 | **6** | 🟡 **Média** | — | — | — | — |
| **A13** | Serviço de autenticação (login, 2FA) | Serviço | 3 | 3 | 3 | **9** | 🔴 **Alta** | — | — | — | — |
| **A14** | Integração com bancos/Open Finance (se houver) | Serviço | 3 | 3 | 2 | **8** | 🔴 **Alta** | — | — | — | — |
| **A15** | Equipe de desenvolvimento (conhecimento e acessos) | Pessoas | 2 | 2 | 2 | **6** | 🟡 **Média** | — | — | — | — |
| **A16** | Termos de uso e política de privacidade | Documento | 1 | 3 | 1 | **5** | 🟢 **Baixa** | — | — | — | — |

### 3.2. Resumo Quantitativo por Criticidade

| Classificação | Quantidade |
| :--- | :---: |
| 🔴 **Ativos com criticidade Alta** | **9** |
| 🟡 **Ativos com criticidade Média** | **6** |
| 🟢 **Ativos com criticidade Baixa** | **1** |
| **Total de ativos** | **16** |

---

## 4. Classificação dos Ativos (Critérios)

Os ativos foram classificados de acordo com sua importância para a segurança e continuidade do projeto. A pontuação de cada ativo é a soma das notas de Confidencialidade, Integridade e Disponibilidade (variando de 3 a 9):

* 🔴 **Alta (8 a 9 pontos):** ativos que envolvem informações pessoais, financeiras, credenciais ou recursos essenciais ao funcionamento do sistema.
* 🟡 **Média (6 a 7 pontos):** ativos importantes para o desenvolvimento, organização e manutenção do projeto.
* 🟢 **Baixa (3 a 5 pontos):** ativos cuja perda ou exposição teria impacto limitado.

> **Observação metodológica:** As notas de C/I/D são sugestões iniciais sujeitas à validação contínua da equipe. Por esse critério de soma, o ativo **A06** (Aplicação web/mobile) foi classificado como *Média* (7 pontos).

---

## 5. Principais Medidas de Proteção Recomendadas

Para proteger os ativos identificados, recomenda-se considerar as seguintes medidas durante o desenvolvimento do **LifeSync**:

* **Proteção de senhas:** armazenar senhas utilizando algoritmos seguros de *hash*, evitando o armazenamento em texto puro.
* **Controle de acesso:** permitir que cada usuário acesse somente suas próprias informações.
* **Proteção de dados pessoais:** adotar cuidados relacionados à Lei Geral de Proteção de Dados (LGPD).
* **Segurança do banco de dados:** restringir acessos e proteger as informações armazenadas.
* **Backups:** estabelecer uma estratégia de cópias de segurança para evitar perdas de dados.
* **Proteção do código-fonte:** controlar permissões de acesso ao repositório e evitar a publicação de senhas ou chaves de acesso.
* **Comunicação segura:** utilizar HTTPS na futura aplicação para proteger a transmissão de informações.

---

## 6. Considerações Finais

O inventário de ativos permite compreender quais recursos e informações precisarão de proteção no **LifeSync**. A identificação desses elementos é uma etapa importante para o planejamento da segurança do sistema.

As medidas apresentadas são recomendações para as futuras etapas do projeto e deverão ser avaliadas e aplicadas conforme o desenvolvimento da aplicação. Este documento poderá ser atualizado conforme novos recursos, tecnologias e necessidades de segurança forem definidos.