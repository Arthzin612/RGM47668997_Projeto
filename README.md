# 📚 Projeto: Estruturas Lineares em Python

Três mini projetos desenvolvidos para a disciplina de **Programação de Computadores** — 1º Semestre 2026.  
Professor: Marco Antonio Sanches | Universidade Cruzeiro do Sul

---

## 📁 Organização do Repositório

```
projeto_estruturas_lineares/
├── desafio_01_votacao.py
├── desafio_02_editor_pilha.py
├── desafio_03_fila_atendimento.py
└── README.md
```

---

## ✅ Desafio 1 — Sistema de Votação de Representantes

### Problema que resolve
Registra votos para a eleição do representante de classe entre três candidatos: **Ana**, **Bruno** e **Carlos**. Ao final, exibe a contagem e declara o vencedor (ou empate).

### Estruturas utilizadas
- **Lista** (`votos = []`) para armazenar cada voto
- **`count()`** para contar os votos de cada candidato
- **`while`** para manter a votação em loop até digitar `"fim"`
- **Condicionais (`if/elif/else`)** para validar votos e detectar empate

### Como executar
```bash
python desafio_01_votacao.py
```

### Exemplo de entrada e saída
```
Digite o nome do candidato (fim para encerrar): ana
  ✔ Voto registrado para Ana!
Digite o nome do candidato (fim para encerrar): bruno
  ✔ Voto registrado para Bruno!
Digite o nome do candidato (fim para encerrar): ana
  ✔ Voto registrado para Ana!
Digite o nome do candidato (fim para encerrar): fim

========================================
        RESULTADO DA VOTAÇÃO
========================================
Ana:    2 voto(s)
Bruno:  1 voto(s)
Carlos: 0 voto(s)
----------------------------------------
O vencedor é: Ana 🎉
```

---

## ✅ Desafio 2 — Editor de Texto com Pilha (Desfazer)

### Problema que resolve
Simula um editor de texto simples onde o usuário digita palavras uma a uma. A opção **desfazer** remove a última palavra digitada, usando o conceito de **Pilha (Stack)**.

### Estruturas utilizadas
- **Lista como Pilha** (`pilha = []`) — estrutura LIFO
- **`append()`** para empilhar a palavra no topo
- **`pop()`** para desempilhar (remover a última palavra)
- **`" ".join(pilha)`** para montar o texto atual
- Verificação de **pilha vazia** antes do `pop()` para evitar erro

### Como executar
```bash
python desafio_02_editor_pilha.py
```

### Exemplo de entrada e saída
```
[1] - Digitar palavra
[2] - Desfazer última palavra
[3] - Mostrar texto
[4] - Sair
Escolha uma opção: 1
Digite uma palavra: minha
  ✔ Palavra adicionada: minha

Escolha uma opção: 1
Digite uma palavra: terra
  ✔ Palavra adicionada: terra

Escolha uma opção: 3
  Texto atual: minha terra

Escolha uma opção: 2
  ↩ Palavra removida: terra

Escolha uma opção: 3
  Texto atual: minha
```

---

## ✅ Desafio 3 — Fila de Atendimento Universitário

### Problema que resolve
Organiza o atendimento na secretaria acadêmica. Cada aluno retira uma senha ao chegar. O atendimento segue a **ordem de chegada**, usando o conceito de **Fila (Queue)**.

### Estruturas utilizadas
- **Lista como Fila** (`fila = []`) — estrutura FIFO
- **`append()`** para adicionar aluno no **final** da fila
- **`pop(0)`** para remover o **primeiro** aluno (próximo a ser atendido)
- **`enumerate()`** para exibir a posição de cada aluno
- Verificação de **fila vazia** antes do `pop(0)` para evitar erro

### Como executar
```bash
python desafio_03_fila_atendimento.py
```

### Exemplo de entrada e saída
```
[1] - Retirar senha
[2] - Chamar próximo aluno
[3] - Mostrar fila
[4] - Sair
Escolha uma opção: 1
Nome do aluno: Marco
  ✔ Marco entrou na fila de atendimento.
     Senha: 001

Escolha uma opção: 3
  Fila atual:
    1º - Marco  (Senha: 001)

Escolha uma opção: 2
  📢 Chamando aluno: Marco
     Senha: 001
     (A fila está agora vazia)

Escolha uma opção: 3
  A fila está vazia.
```

---

## 🧠 Conceitos-chave aprendidos

| Conceito | Estrutura | Método de entrada | Método de saída |
|----------|-----------|-------------------|-----------------|
| Lista comum | `list` | `append()` | `remove()` / índice |
| Pilha (Stack) | `list` como LIFO | `append()` | `pop()` |
| Fila (Queue) | `list` como FIFO | `append()` | `pop(0)` |
