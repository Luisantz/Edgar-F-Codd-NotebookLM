# Relational Thinking: Estudos sobre Bancos de Dados

## Contexto e Objetivos
Este repositório nasce da inspiração no trabalho de **Edgar F. Codd** e na curadoria feita no Notebook LM.  
Objetivos principais:
- Explorar os fundamentos do modelo relacional e sua relevância histórica.  
- Comparar SQL e NoSQL em cenários práticos e atuais.  
- Consolidar um miniguia de estudo que sirva como referência para revisões futuras.  

---

## Curadoria de Fontes
Fontes abertas selecionadas e utilizadas no Notebook LM:
1. https://www.youtube.com/watch?v=rAvSVrLJ8XY
2. https://www.digitalocean.com/community/tutorials/database-normalization  
3. https://www.dataversity.net/articles/a-brief-history-of-non-relational-databases/
4. https://www.sqlservercentral.com/articles/codds-rules
5. Artigos acadêmicos sobre bancos híbridos SQL/NoSQL  
   

---

## Engenharia de Prompts e "Cicatrizes"
Registro das perguntas estratégicas e variações de prompts testadas:

- **Prompt inicial:**  
  *"Explique de maneira detalhada, porém simples a respeito da metodologia e logica de Edgar codd e utilize exemplos de referencias do dia a dia para que fique menos massante e mais fácil de se entender"*  
  - Resultado: trouxe resumo teórico, mas faltaram exemplos práticos.  
  - Ajuste: adicionei *"com exemplos em SQL"* para melhorar a resposta.  

- **Prompt de comparação:**  
  *"Compare ACID e BASE com exemplos práticos."*  
  - Resultado: respostas claras, mas precisei pedir analogias para fixar melhor.  

- **Cicatrizes (dificuldades):**  
  - Algumas fontes eram superficiais.  
  - Precisei variar a formulação dos prompts para obter referências acadêmicas.  

---

## Miniguia de Estudo 

### Resumos Estruturados
- Modelo Relacional: tabelas, tuplas, atributos.  
- SQL: consultas estruturadas, ACID.  
- NoSQL: flexibilidade, escalabilidade, BASE.  
- Evolução: IMS → Relacional → NoSQL → Bancos híbridos.  

### Glossário
- **Relacional:** modelo baseado em tabelas.  
- **Álgebra Relacional:** operações matemáticas sobre dados.  
- **ACID:** Atomicidade, Consistência, Isolamento, Durabilidade.  
- **BASE:** Basicamente Disponível, Estado Suave, Consistência Eventual.  
- **Sharding:** divisão de dados em múltiplos servidores.  
- **Consistência Eventual:** modelo de consistência em sistemas distribuídos.  

### Prompts Reutilizáveis
- *"Explique a diferença entre ACID e BASE com exemplos práticos."*  
- *"Mostre como modelar um pedido de e-commerce em SQL e NoSQL."*  
- *"Resuma o artigo de Edgar F. Codd em 10 pontos principais."*  
- *"Liste vantagens e desvantagens de bancos relacionais e NoSQL."*  

---

##  Próximos Passos
- Adicionar exemplos em código (SQL e NoSQL).  
- Criar diagramas ilustrativos de modelagem.  
- Explorar bancos de grafos e casos de uso em IA.  
