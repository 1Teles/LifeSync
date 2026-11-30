# 🎬 Roteiro do Vídeo — LifeSync (15 min)

**Projeto Acadêmico Interdisciplinar:** Gestão de Projetos · Análise de Dados · Segurança da Informação · Pesquisa Operacional

> **💡 Como usar este roteiro:**
> * Cada bloco indica o **tempo**, o **apoio visual na tela** e a **fala sugerida** (calculada para um ritmo confortável de ~125 palavras por minuto).
> * As falas estão marcadas como `Voz 1`, `Voz 2`, etc., para distribuição livre entre os integrantes.
> * Trechos destacados em **`[COLCHETES]`** indicam pontos que a equipe deve confirmar ou completar antes da gravação.
> * Todos os números e fatos foram extraídos diretamente dos arquivos do repositório.

---

## ⏱️ Visão Geral do Cronograma

| Bloco | Tempo | Duração |
| :--- | :---: | :---: |
| **1. Abertura** | `0:00 – 1:00` | 1 min |
| **2. Gestão de Projetos** | `1:00 – 3:00` | 2 min |
| **3. Análise de Dados** | `3:00 – 6:00` | 3 min |
| **4. Segurança da Informação** | `6:00 – 8:00` | 2 min |
| **5. Pesquisa Operacional** | `8:00 – 11:00` | 3 min |
| **6. Integração** | `11:00 – 13:00` | 2 min |
| **7. GitHub e Conclusão** | `13:00 – 15:00` | 2 min |

---

## 1. Abertura (`0:00 – 1:00`)

* **🖥️ Na tela:** Logotipo ou título **"LifeSync"**; em seguida, um slide simples contendo **Empresa · Problema · Objetivo** *(sem nomes completos nem RAs)*.

> **🎙️ Voz 1:**
> Olá! Somos a equipe do projeto LifeSync. A LifeSync é uma empresa fictícia da área de tecnologia da informação, criada para este projeto acadêmico, com foco em organização pessoal e controle financeiro.
>
> O problema que identificamos é comum: muitas pessoas têm dificuldade para organizar tarefas, administrar o tempo e acompanhar receitas e despesas. Quando essas informações ficam espalhadas em várias ferramentas, fica difícil enxergar a rotina como um todo.
>
> Nosso objetivo foi planejar e documentar uma solução conceitual que reúna tarefas, calendário, anotações e controle financeiro em um único ambiente, aplicando quatro disciplinas: gestão de projetos, análise de dados, segurança da informação e pesquisa operacional.
>
> Um aviso importante: o LifeSync é uma proposta conceitual, não um aplicativo pronto. Nos próximos minutos, mostramos como cada disciplina contribuiu para o projeto.

---

## 2. Gestão de Projetos (`1:00 – 3:00`)

* **🖥️ Na tela (nesta ordem):** TAP (seção do objetivo SMART) ➔ EAP ➔ Cronograma ➔ Matriz RACI ➔ Tabela de riscos iniciais do TAP.

> **🎙️ Voz 2:**
> Começamos pelo Termo de Abertura do Projeto, o TAP, que define justificativa, escopo, entregas, premissas e restrições. O escopo é claro: documentação e planejamento. Ficou fora do escopo desenvolver um aplicativo funcional ou usar dados financeiros reais dos integrantes.
>
> O objetivo SMART está na análise de dados: analisar, até 12 de novembro de 2026, uma amostra de 200 avaliações públicas do aplicativo Mobills, usando Python, para calcular indicadores, aplicar estatística e identificar os temas das avaliações negativas. É específico, mensurável pelas 200 avaliações, alcançável com ferramentas gratuitas, relevante para os requisitos e tem prazo definido.
>
> A EAP divide o trabalho em cinco grandes pacotes: gestão, análise de dados, segurança, pesquisa operacional e integração e entrega. O cronograma vai de 24 de outubro a 30 de novembro, com várias atividades em paralelo.
>
> A matriz RACI define, para cada uma das seis áreas de trabalho, quem executa, quem aprova, quem é consultado e quem é informado, sempre com um único aprovador por área.
>
> Nos riscos, o TAP lista seis, com medidas preventivas. Os de impacto alto são atraso nas atividades, problemas com dados ou análises e falta de integração entre as disciplinas. Para custos, o projeto usa recursos que a equipe já tem: computadores, GitHub, Python e Google Colab. **`[CONFIRMAR: inserir a estimativa de custos do grupo, se houver.]`**

---

## 3. Análise de Dados (`3:00 – 6:00`)

* **🖥️ Na tela:** Trecho do relatório de preparação ➔ Notebook no Colab com os KPIs ➔ Gráfico de distribuição das notas ➔ Gráfico de temas das avaliações negativas ➔ Boxplot *(passagem rápida)*.

> **🎙️ Voz 3:**
> Para a análise de dados, usamos 200 avaliações públicas do Mobills, um concorrente do LifeSync, coletadas na Play Store em 6 de novembro de 2026 com Python e a biblioteca `google-play-scraper`. O período vai de 13 de setembro a 5 de novembro.
>
> Na limpeza, verificamos nulos, duplicados e comentários vazios, e encontramos zero em todos. Padronizamos o texto e criamos variáveis novas, como tamanho do comentário e classe da nota. Nenhum registro foi removido e o arquivo original foi preservado.
>
> Os KPIs foram três: nota média de 3,56; 61% de avaliações positivas; e 33,5% de negativas.

> **🎙️ Voz 4:**
> Na estatística, a mediana foi 5 e a média 3,56, então as notas baixas puxam a média para baixo. O desvio padrão de 1,76 mostra experiências muito diferentes entre os usuários. O gráfico mostra que as notas se concentram nos extremos: 109 avaliações de cinco estrelas e 53 de uma estrela.
>
> Também calculamos a correlação entre o tamanho do comentário e a nota: Pearson de menos 0,64 e Spearman de menos 0,66. Ou seja, comentários mais longos tendem a vir com notas mais baixas, porque quem tem problema explica melhor. Detectamos ainda 8 comentários atípicos, 4% da amostra.
>
> Nas 67 avaliações negativas, os temas mais citados foram sincronização, com 25 menções; falhas técnicas, com 20; saldos e lançamentos, com 19; e cobranças e preços, com 15.

> **🎙️ Voz 3:**
> Na leitura crítica, há relatos de saldos que não batem e de integração bancária instável. Isso indica que a confiabilidade da informação financeira é um ponto sensível e orienta requisitos do LifeSync. Mas há limites: a amostra cobre só cerca de sete semanas, a nota média da amostra é menor que a da loja, que é 4,17, a classificação foi feita por palavras-chave e correlação não prova causa. Os dados mostram a percepção dos usuários do Mobills, não o desempenho do LifeSync.

---

## 4. Segurança da Informação (`6:00 – 8:00`)

* **🖥️ Na tela:** Inventário de ativos ➔ Tabela de ameaças e vulnerabilidades ➔ Matriz de riscos *(destaque nos riscos altos)* ➔ Coluna de controles.

> **🎙️ Voz 5:**
> Na segurança, partimos dos ativos, ou seja, do que precisa ser protegido. O inventário reúne dados pessoais, dados financeiros, credenciais de acesso, tarefas, calendário, anotações, banco de dados, código-fonte, repositório e backups. A maioria tem importância alta, porque envolve dados pessoais, financeiros e credenciais.
>
> Para cada ativo, levantamos ameaças e vulnerabilidades: vazamento de dados, roubo de senhas, acesso aos dados de outro usuário, injeção de SQL, vazamento de chaves no repositório e falha em serviços de terceiros, como integrações bancárias. Sempre relacionamos o impacto a confidencialidade, integridade ou disponibilidade.
>
> Na matriz de riscos, calculamos risco igual a probabilidade vezes impacto, de 1 a 25. Cinco riscos ficaram na faixa alta: vazamento de dados pessoais e roubo de credenciais, ambos com 20 pontos; e exposição dos dados financeiros, perda ou corrupção do banco de dados e backup inexistente ou sem restauração, com 15 pontos cada.

> **🎙️ Voz 6:**
> Os controles propostos incluem controle de acesso por usuário, senhas com hash seguro, HTTPS, backups com teste de restauração e nunca publicar chaves no repositório. As políticas seguem a LGPD: finalidade, necessidade, transparência e segurança. **`[CONFIRMAR: resumir aqui as políticas e o plano de resposta a incidentes do grupo, como identificar, conter, recuperar e comunicar.]`**
>
> Tudo isso são propostas acadêmicas: não afirmamos que foram implementadas ou testadas.

---

## 5. Pesquisa Operacional (`8:00 – 11:00`)

* **🖥️ Na tela:** Tabela de variáveis e função objetivo ➔ Restrições ➔ Notebook Python *(célula do `linprog` e saída)* ➔ Tabela de resultados dos cenários ➔ Tabela de sensibilidade ➔ Tabela do modelo de minimização.

> **🎙️ Voz 7:**
> Na pesquisa operacional, começamos com uma pesquisa de campo no Google Forms, com 15 respostas válidas. Entre os respondentes, 80% disseram que às vezes deixam de fazer algo importante por falta de organização, e 53% usariam um aplicativo que reunisse áreas da rotina. A amostra é pequena e só descreve essas 15 pessoas.
>
> O Modelo 1 é de maximização. As variáveis são as horas semanais em seis atividades: trabalho, estudo, exercício, sono e descanso, lazer, e organização pessoal e financeira. A função objetivo maximiza uma pontuação estimada, com um peso por hora para cada atividade.
>
> As restrições são: as horas somam 140 por semana, que são as 168 da semana menos 28 de refeições, deslocamento e higiene; trabalho mais estudo no máximo 60 horas; limites mínimos e máximos por atividade; e horas não negativas.

> **🎙️ Voz 8:**
> Resolvemos em Python com o `linprog`, da biblioteca SciPy. Em três cenários, a pontuação foi 1.115,5 para o estudante, 1.084 para o trabalhador e 1.095,5 para o equilibrado.
>
> Na análise de sensibilidade, no cenário equilibrado, reduzir o máximo de sono de 63 para 49 horas faz a pontuação cair de 1.095,5 para 1.063. E, se o peso do lazer cai de 7,5 para 6, a solução reduz o lazer de 25 para 14 horas. Isso mostra que o resultado depende das premissas.
>
> O Modelo 2 é de minimização de custo. Ele escolhe horas por alternativa, como videoaula, grupo de estudo, caminhada e planilha, para cumprir metas semanais de estudo, saúde, finanças e lazer, com no máximo 40 horas. O custo mínimo foi R$ 75,18 por semana, usando cerca de 35,5 horas.
>
> Houve também uma variante que minimiza o tempo com orçamento de R$ 120: com a opção de aplicativo, 28,4 horas; sem ela, 31,7. Uma diferença de cerca de 3,2 horas por semana, mas apenas uma simulação com premissas do grupo, não um resultado observado.

---

## 6. Integração (`11:00 – 13:00`)

* **🖥️ Na tela:** Diagrama simples com três colunas (**Dados · Riscos · Otimização**) ligadas ao centro: **"Requisitos do LifeSync"** *(pode ser apresentado em um slide)*.

> **🎙️ Voz 1:**
> Agora, como tudo isso sustenta o mesmo projeto. O ponto de partida é o TAP, que define o objetivo e o escopo, e a gestão acompanha as quatro frentes por EAP, cronograma e RACI.

> **🎙️ Voz 2:**
> A análise de dados mostrou que, no Mobills, as reclamações giram em torno de sincronização, falhas e saldos que não batem. Isso virou requisito de confiabilidade e de consistência das informações no diagnóstico do LifeSync.

> **🎙️ Voz 5:**
> Esse mesmo ponto aparece na segurança. Dados financeiros, credenciais e integração com bancos estão entre os ativos e riscos mais críticos. Ou seja, o que os usuários reclamam, como dado errado e instabilidade, é também o que a matriz de riscos prioriza, como integridade e disponibilidade.

> **🎙️ Voz 7:**
> A pesquisa operacional completa o quadro. A pesquisa de campo indicou que organizar tarefas, planejar estudos e controlar finanças são as funcionalidades mais desejadas. Os modelos mostram, de forma quantitativa e com premissas explícitas, como decidir onde usar o tempo e o dinheiro, e o que muda quando uma alternativa, como o aplicativo, entra na conta.
>
> Em resumo: dados dizem o que os usuários sentem, segurança diz o que precisa ser protegido e a otimização mostra como decidir com recursos limitados. Tudo isso dentro de um plano de projeto.

---

## 7. GitHub e Conclusão (`13:00 – 15:00`)

* **🖥️ Na tela:** Página principal do repositório no GitHub ➔ Pastas numeradas ➔ Pasta `06-evidencias` *(integrantes e reuniões)* ➔ Histórico de commits.

> **🎙️ Voz 3:**
> Todo o trabalho está organizado no GitHub, em pastas numeradas que seguem a ordem do projeto: documentação, empresa e problema, gestão de projetos, análise de dados, segurança, pesquisa operacional, evidências, vídeo e referências.
>
> Na pasta de evidências, cada integrante tem uma subpasta com prints do repositório e o histórico de commits, e há as atas das reuniões de 10, 12 e 23 de novembro. Os commits mostram que o trabalho foi construído em etapas e em equipe.

> **🎙️ Voz 4:**
> As limitações precisam ficar claras. O LifeSync é conceitual e nada foi implementado. A análise de dados usa uma amostra de sete semanas de um concorrente. A pesquisa de campo tem 15 participantes. Os modelos de otimização dependem de premissas que o grupo definiu. E as medidas de segurança são propostas, não testadas.

> **🎙️ Voz 1:**
> Mesmo assim, alcançamos o que o projeto se propôs: caracterizamos a empresa e o problema; planejamos com TAP, EAP, cronograma e RACI; analisamos 200 avaliações com Python; mapeamos ativos, ameaças e riscos; e formulamos dois modelos de otimização. Obrigado por assistir!
