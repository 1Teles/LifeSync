# Inventário de Ativos — LifeSync

Este documento apresenta o levantamento dos ativos de informação, software, infraestrutura, serviços, pessoas e documentos do projeto **LifeSync**, incluindo a avaliação de Confidencialidade (**C**), Integridade (**I**), Disponibilidade (**D**) e Criticidade.

## 1. Tabela de Ativos

| ID | Ativo | Tipo | C | I | D | Pontuação | Criticidade | Dono | Justificativa das notas | Ameaças associadas | Vulnerabilidades associadas |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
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

---

## 2. Resumo da Criticidade

| Classificação | Quantidade |
| :--- | :---: |
| 🔴 **Ativos com criticidade Alta** | **9** |
| 🟡 **Ativos com criticidade Média** | **6** |
| 🟢 **Ativos com criticidade Baixa** | **1** |
| **Total de ativos** | **16** |

---

## 3. Notas e Critérios

* **C / I / D:** Confidencialidade, Integridade e Disponibilidade.
* **Cálculo da Criticidade:** Definida pela soma `C + I + D` (conforme limites estabelecidos na aba *Legenda* da planilha original).
* **Observação:** Notas C/I/D são sugestões iniciais da IA, a validar pela equipe. O ativo **A06** ficou classificado como *Média* por esse critério.