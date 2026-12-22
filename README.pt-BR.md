# Segundo Cérebro de Cibersegurança: de Kevin Mitnick ao Zero Trust

[English](README.md) | **Português**

Um notebook de estudos criado no Gemini Notebook (antigo NotebookLM) para um desafio da DIO. Ele responde perguntas sobre engenharia social e segurança defensiva usando só as fontes que selecionei, e cita cada uma.

**Abrir o notebook:** [A Arte da Fuga e da Cibersegurança](https://notebook.google.com/notebook/1d92686b-0163-4f42-b968-ea2fc6418aa6) (é preciso ter uma conta Google)

## Objetivo

Entender como a engenharia social explora pessoas, a partir do caso Kevin Mitnick, e quais defesas atuais reduzem esse risco.

Meu foco é segurança defensiva. Pentest (teste de invasão) e GRC (governança, riscos e conformidade) aparecem só como visão geral.

## Fontes

O notebook tem 45 fontes. Não confio em todas do mesmo jeito, por isso elas estão agrupadas pelo papel que cumprem.

| Grupo | Fontes | Por que entraram |
| --- | --- | --- |
| **Referências oficiais (14)** | NIST: [CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf), CSF 2.0 Resource & Overview Guide, [SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) (Zero Trust), [SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) (autenticação), [SP 800-61r3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf) (resposta a incidentes), [SP 800-115](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf) (testes de segurança), [FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf), página do FIPS 204, duas páginas do projeto pós-quântico e o anúncio dos padrões. MITRE ATT&CK: [T1566](https://attack.mitre.org/techniques/T1566/), [T1598](https://attack.mitre.org/techniques/T1598/), [T1684.001](https://attack.mitre.org/techniques/T1684/001/) | Publicadas por quem escreve os padrões ou mantém o framework. Têm a palavra final quando as fontes divergem. |
| **Relato do próprio Mitnick (4 vídeos)** | How a Hacker Convinced Motorola to Send Him Source Code; Talks at Google; The Art of Invisibility, com o agente do FBI Jeff Lanza; Sample Speaking Clips | Relato em primeira mão dos ataques. Bom para saber o que aconteceu, mas é a versão de uma pessoa só. |
| **Contexto biográfico (6)** | Wikipédia (Kevin Mitnick); Kevin Mitnick: The Hacker Who Became a Security Legend; quatro vídeos brasileiros do YouTube | Fontes secundárias, usadas como contexto e nunca como base para um controle técnico. |
| **Explicações técnicas (21)** | CSF 2.0: Microsoft Learn, Palo Alto Networks, Arctic Wolf, Kiteworks, Safe Security, SCF, TECBR. ISO 27001: DQS, AmagisTech. Zero Trust, ZTNA e SASE: Tufin, Navijin, Jazz Security, The Network DNA, Zero Trust Architecture Explained. Pós-quântica: Encryption Consulting, QCecuring, Check Point, B2Bnetwork, Complete Guide to FIPS 203/204/205, Which NIST PQC Standards Are Final. Segurança web: OWASP Top 10 | Mais fáceis de ler do que os padrões. Várias são de empresas que vendem produtos, então confiro o que dizem no grupo oficial. |

### O que foi removido

A primeira versão tinha 50 fontes. Quatorze saíram: quatro PDFs de livros (têm direitos autorais e não podem ser compartilhados), dois relatórios de pesquisa gerados por IA (eram citados como se fossem fontes primárias) e oito páginas fora do tema ou que eram ferramentas e catálogos, não material de estudo. Nove documentos oficiais do NIST e do MITRE entraram.

## Diretriz de comportamento

Esta instrução está salva nas configurações de chat do notebook:

> Comporte-se como um especialista em cibersegurança defensiva e engenharia social. Explique em português do Brasil, de forma didática, usando apenas as fontes deste notebook e citando-as. Relacione os casos de Kevin Mitnick com as defesas atuais e avise quando as fontes não cobrirem o assunto.

![Diretriz sendo salva nas configurações do chat](evidence/behavior-guideline.jpg)

## Perguntas e respostas

As perguntas foram feitas com as 45 fontes ativas. As respostas abaixo são resumos; os prints mostram o começo de cada resposta original, com os marcadores de citação.

### 1. Quais técnicas de engenharia social Kevin Mitnick usava, por que funcionavam, e a quais técnicas do MITRE ATT&CK elas correspondem?

Por telefone, ele se passava por colega, suporte de TI ou técnico de campo e guiava a vítima passo a passo. Funcionava porque as empresas confiavam em quem soava como alguém de dentro e não confirmavam a identidade por outro canal. O notebook relacionou isso a Impersonation (T1684.001), Phishing for Information (T1598), sua variante por voz (T1598.004) e Phishing (T1566).

**Fontes citadas:** MITRE ATT&CK T1566, T1598 e T1684.001; NIST SP 800-207; NIST SP 800-63B; Sample Speaking Clips; The Art of Invisibility (com Jeff Lanza); O Hacker Lendário; O Hacker Que Humilhou o FBI; O Hacker Que Mais Deu Trabalho para o FBI.

![Resposta da pergunta 1](evidence/q1-mitnick-techniques.jpg)

### 2. Como Mitnick conseguiu o código-fonte da Motorola, e que controles do NIST SP 800-207 e do SP 800-63B teriam impedido isso?

Dizendo ser "Rick", do centro de P&D de Arlington Heights, ele descobriu que a gerente do projeto estava de férias e ligou para a colega dela, Alicia. Por telefone, orientou Alicia a compactar o código e enviá-lo por FTP para um endereço externo. Quando a transferência falhou, o gerente de segurança emprestou a ela o próprio login do proxy. O notebook aponta três falhas: confiança em quem parecia "interno", acesso sem verificação por sessão e credenciais compartilhadas.

**Fontes citadas:** How a Hacker Convinced Motorola to Send Him Source Code; Talks at Google; The Art of Invisibility (com Jeff Lanza); O Hacker Que Mais Deu Trabalho para o FBI; NIST SP 800-207; NIST SP 800-63B; Tufin; Zero Trust Architecture Explained.

![Resposta da pergunta 2](evidence/q2-motorola-controls.jpg)

### 3. Segundo o documento oficial NIST CSWP 29, como as seis funções do CSF 2.0 ajudam contra o ataque de Mitnick à Motorola?

A resposta começa com uma ressalva: o documento não menciona Mitnick nem a Motorola, então a relação é uma interpretação. Depois aplica cada função:

| Função | Aplicada ao caso |
| --- | --- |
| Governar | Política contra compartilhar credenciais e liberar código por telefone |
| Identificar | Código-fonte registrado como ativo crítico |
| Proteger | Treinamento, menor privilégio, prevenção contra perda de dados |
| Detectar | Alerta para uma transferência FTP incomum a um endereço desconhecido |
| Responder | Derrubar a sessão e revogar a conta exposta |
| Recuperar | Achar a causa raiz e atualizar políticas e treinamento |

**Fontes citadas:** NIST CSWP 29 (CSF 2.0); NIST SP 800-61r3; NIST CSF 2.0 Resource & Overview Guide.

![Resposta da pergunta 3](evidence/q3-nist-csf-functions.jpg)

Ao abrir uma citação, aparecem o trecho exato e o documento de onde ele veio:

![Citação aberta no trecho do NIST CSWP 29](evidence/citation-detail.jpg)

### 4. Qual a diferença entre VPN, ZTNA e SASE, e como isso se relaciona com o NIST SP 800-207?

A VPN conecta o usuário a um segmento inteiro da rede, então um login roubado pode alcançar muitos sistemas. O ZTNA conecta um usuário e um dispositivo verificados a uma aplicação por vez. O SASE é a plataforma em nuvem que junta o ZTNA a outros serviços de segurança e ao SD-WAN. O NIST SP 800-207 define os princípios de Zero Trust por trás disso e não indica produtos.

**Fontes citadas:** NIST SP 800-207; Navijin; Tufin; The Network DNA; Jazz Security; Zero Trust Architecture Explained.

![Resposta da pergunta 4](evidence/q4-vpn-ztna-sase.jpg)

### 5. O que mudou com os padrões pós-quânticos FIPS 203, 204 e 205, segundo as fontes do NIST?

O NIST aprovou os três em 13 de agosto de 2024. O FIPS 203 (ML-KEM) trata do estabelecimento de chaves; o FIPS 204 (ML-DSA) é o principal padrão de assinatura digital; o FIPS 205 (SLH-DSA) é uma alternativa baseada em hash. Eles substituem métodos como RSA e curvas elípticas, ao custo de chaves e assinaturas maiores. A resposta também traz o ponto que amarra o notebook: uma criptografia mais forte não impediria alguém de ser convencido a enviar o arquivo.

**Fontes citadas:** anúncio do NIST sobre os três primeiros padrões; FIPS 204 (NIST CSRC); Encryption Consulting; QCecuring; Complete Guide to FIPS 203/204/205; Check Point; B2Bnetwork.

![Resposta da pergunta 5](evidence/q5-post-quantum.jpg)

## Conferência das respostas

Uma citação mostra de onde a resposta veio, não que ela está certa. A comparação com os documentos oficiais revelou estes pontos:

- **Regra exagerada.** A resposta 2 diz que o SP 800-63B "proíbe" compartilhar credenciais. O documento diz que o usuário é responsável por não revelá-las, e que seus níveis de garantia não foram feitos para proteger contra quem as revela de propósito. Autenticadores resistentes a phishing dificultam o compartilhamento, mas política e treinamento continuam necessários.
- **Título errado.** A resposta 3 chama o CSWP 29 de "Resource & Overview Guide". Esse é outro documento, o [NIST SP 1299](https://csrc.nist.gov/pubs/sp/1299/final). O CSWP 29 é o próprio framework.
- **Citações fora do lugar.** Na resposta 3, algumas afirmações sobre o caso Motorola são atribuídas a documentos do NIST que nem o mencionam. Os fatos do caso vêm dos vídeos citados na resposta 2.
- **Atualização que faltou.** A resposta 5 dá 2030 e 2035 como datas para aposentar RSA e curvas elípticas. A versão final do [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final), de outubro de 2026, confirma essas datas. Ela também traz prazos mais curtos para os sistemas mais sensíveis do governo dos EUA (fim de 2030 para estabelecimento de chaves, fim de 2031 para assinaturas), que o notebook não menciona.
- **Dois códigos para a mesma coisa.** A resposta 1 relaciona as ligações de Mitnick ao T1598.004, e o guia de estudos ao T1566.004. Os dois são phishing por voz: o primeiro para coletar informações, o segundo para obter acesso.
- **Numeração antiga.** O slide 8 coloca a gestão de credenciais em "A.9", que é da edição de 2013 da ISO 27001. Na edição de 2022, usada aqui, esses controles ficam em A.5 (como o A.5.17, informações de autenticação).
- **Descrição generosa.** O guia de estudos diz que Mitnick definia suas invasões como "white hat". Elas não eram autorizadas e resultaram em prisão.

## Materiais de estudo

| Arquivo | Conteúdo |
| --- | --- |
| [Mapa mental](materials/mind-map.png) | Engenharia social, NIST CSF 2.0, ISO 27001, Zero Trust, autenticação e criptografia pós-quântica |
| [Slides](materials/slides.pdf) (12) | Introdução para iniciantes, a partir do caso Motorola |
| [Guia de estudos](materials/study-guide.pt-BR.md) | Resumo, quiz de 10 perguntas com gabarito, questões dissertativas e glossário |

Os três foram gerados pelo Gemini Notebook, em português, a partir das mesmas 45 fontes.

## O que aprendi

- Escolher bem as fontes pesa mais do que o prompt. Depois que os documentos oficiais entraram, as respostas passaram a citar NIST e MITRE diretamente.
- Pedir um documento específico na pergunta gera citações mais fáceis de conferir.
- A maior parte das defesas contra o ataque de Mitnick é de processo: confirmar a identidade por outro canal, nunca emprestar credenciais e limitar quem pode enviar código para fora.

## Como foi feito

O tema e o notebook original são meus. As respostas e os materiais de estudo foram gerados pelo Gemini Notebook. Nenhum livro, PDF ou outro arquivo de fonte de terceiros está neste repositório.
