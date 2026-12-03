# projeto_final_dio_santander_agente_especialiste_em_infosec

1. A Especialização e o Motivo
O foco foi transformar o agente genérico em um analista que avalia o contexto antes de sugerir correções.

A motivação veio de perceber que IAs genéricas costumam dar respostas prontas e rasas, voltado a ambiente de negócios usando o MITTRE ATTACK e NIST. 
Um profissional sênior de segurança, ao ver um código vulnerável, primeiro pergunta onde ele está rodando (se é produção, se está na internet) para depois calcular o risco real. 
O objetivo foi forçar o agente a ter esse comportamento: entender o ambiente, classificar o impacto técnico e de negócio, e só então entregar o código corrigido.

2. Arquivos Criados e Alterados
Para chegar nesse resultado, alterei os arquivos Markdown que o agente lê:

skills/vulnerability-analysis/SKILL.md (Criado): Define o roteiro de atuação. Estabelece a regra de perguntar o contexto antes de agir, define o formato de saída obrigatório (com impacto e severidade) e obriga o uso de consultas parametrizadas na correção.

agent/knowledge/security-basics.md (Criado): Base de conhecimento sobre segurança. Inclui as diretrizes para usar o MITRE ATT&CK e o NIST CSF 2.0, além de listar as perguntas obrigatórias de contexto (ambiente, exposição, banco de dados).

agent/persona.md (Alterado): Ajustei a persona para que o agente assuma o papel de um Analista Sênior de Segurança Defensiva.

AGENTS.md (Alterado): Adicionei a linha na tabela de skills para mapear os gatilhos (palavras-chave) que ativam a nova análise de vulnerabilidade.

3. Como Rodar e a Melhoria Escolhida
Harness: Hermes (rodando no terminal do VS Code).
Melhoria escolhida: Cruzamento de dados usando MITRE ATT&CK e NIST CSF 2.0. Em vez de apenas apontar o erro, o agente agora explica como um atacante exploraria aquilo (ATT&CK) e qual o impacto para a governança da empresa (NIST).

Passo a passo para testar:

Clone o repositório e abra o terminal dentro da pasta do projeto.

Inicie o Hermes: hermes

Crie um arquivo app.py com um login vulnerável (concatenação de strings no SQL).

No chat, peça: "Analise a segurança do app.py."
