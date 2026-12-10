# ChainGuard Ledger — Arquitetura de Rastreabilidade Encadeada

> **Camada lógica de integridade transacional baseada em continuidade de estado, descarte efêmero de dados temporários e bloqueio silencioso (`ERRO 702`).**  
> *<sub>Em palavras simples: não basta anotar o que saiu de uma conta e foi para outra — o sistema precisa provar **quem é** e **quem pode** mover aquele passo agora, apagando o rastro temporário em seguida e travando sem dar pista se alguém tentar burlar.</sub>*

---

## 1. O Problema (Gargalo Atual)
Em muitas operações digitais e financeiras, a identidade do titular é validada na entrada, mas as movimentações seguintes são avaliadas de forma isolada ou com excesso de atrito. Isso abre espaço para:

* **Tentativas de repetição (*replay attacks*) e manipulação de sequência**  
  *<sub>Traduzindo: é como pegar um comprovante ou código que já funcionou ontem e tentar passar ele de novo hoje para repetir o movimento.</sub>*
* **Foco no rastreio do ativo em detrimento da governança de quem autoriza**  
  *<sub>Traduzindo: muita gente rastreia o caminho do papel ou do saldo, mas não amarra com força quem realmente tem permissão para mexer nele naquele momento — como se você comprasse 100 papéis e a regra não exigisse duas barreiras reais antes de alguém tentar vender no seu lugar.</sub>*
* **Mensagens de erro diagnósticas que entregam sinais ao invasor**  
  *<sub>Traduzindo: se o sistema diz exatamente o que deu errado, ele acaba dando mapa para quem está tentando arrombar a porta.</sub>*

---

## 2. A Solução Proposta
Em vez de exigir a troca do sistema central ou criar novas chaves do zero, esta arquitetura atua como uma **camada complementar de integridade** sobre as credenciais e validações que a instituição já possui:

1. **Rastreabilidade Encadeada (*State Chaining*)**  
   Toda nova operação precisa estar ligada ao último estado confirmado da conta. Quebrar ou pular um elo invalida a sequência.  
   *<sub>Traduzindo: cada passo exige o anterior intacto; se alguém tenta forçar uma etapa fora da ordem, a corrente trava.</sub>*

2. **Ciclo de Vida Efêmero (`Criar → Confirmar → Apagar`)**  
   Os dados temporários gerados para validar uma etapa são descartados imediatamente após a confirmação, reduzindo a superfície de exposição.  
   *<sub>Traduzindo: o dado daquela validação nasce, cumpre o papel e some — não fica dando sopa depois que o ciclo fecha.</sub>*

3. **Bloqueio Silencioso (`ERRO 702`)**  
   Qualquer tentativa de adulteração, repetição ou quebra de sequência interrompe o fluxo com uma resposta genérica (`ERRO 702`), sem fornecer pistas ao atacante, enquanto o motivo real fica restrito à auditoria interna.  
   *<sub>Traduzindo: bateu errado ou tentou repetir, caiu no bloqueio seco — sem dar dica do que falhou, enquanto o registro interno guarda a verdade.</sub>*

4. **Recuperação sem Perda de Histórico**  
   Em caso de perda ou revogação de dispositivo/credencial, a validação cadastral da própria instituição permite emitir uma nova autorização mantendo intacta a continuidade do livro-caixa anterior.  
   *<sub>Traduzindo: se a chave ou o aparelho se perde ou quebra, você não apaga a história do que já foi feito — valida quem você é na instituição e segue a linha do tempo com segurança.</sub>*

---

## 3. Como Testar o Simulador Visual

Este repositório inclui um protótipo interativo (`index.html`) que permite testar todo o fluxo diretamente no navegador, sem necessidade de servidor ou instalação.  
*<sub>Traduzindo: você abre o arquivo no navegador e mexe na prática, sem precisar instalar programa pesado nem configurar servidor.</sub>*

### Passo a Passo da Demonstração
1. **Abrir o painel:** Baixe ou abra o arquivo `index.html` em qualquer navegador moderno.
2. **Executar uma operação legítima:**
   * Crie uma nova operação no livro-caixa;
   * Gere o desafio de validação da etapa;
   * Confirme a operação e observe o encadeamento do novo registro e a limpeza automática do estado temporário (`[APAGADO / VAZIO — CICLO CONCLUÍDO]`).
3. **Simular tentativas de fraude (`ERRO 702`):**
   * Utilize os controles de simulação de ataque (*Replay Attack* ou *Adulteração de Elo*);
   * Observe o bloqueio imediato da operação sem alteração de saldo e sem exposição técnica na resposta externa.
4. **Testar recuperação de acesso:**
   * Simule a revogação de uma credencial/dispositivo comprometido após validação institucional e confirme que novas operações continuam encadeadas ao histórico original.

---

## 4. Escopo deste Repositório
* **Objetivo:** Prova de conceito visual e funcional da lógica de encadeamento, higiene de estado e resposta silenciosa.
* **Ambiente:** Simulação client-side para demonstração técnica e executiva de fluxo.  
  *<sub>Traduzindo: é uma demonstração prática para mostrar a lógica funcionando na tela — o começo da conversa, não um sistema bancário pronto para ir ao ar sozinho.</sub>*
