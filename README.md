# 🚗 Verificador de Velocidade

Um projeto simples desenvolvido com **HTML, CSS e JavaScript** que verifica a velocidade informada pelo usuário e exibe uma mensagem indicando se houve excesso de velocidade.

## 📋 Funcionalidades

- Inserção da velocidade em km/h.
- Validação de campo vazio.
- Validação para velocidades inválidas (menor ou igual a 0).
- Informa quando o motorista está dentro do limite permitido.
- Exibe aviso de multa para velocidades acima de **60 km/h**.
- Mensagem de conscientização sobre o uso do cinto de segurança.

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (DOM)

## 📂 Estrutura do projeto

```text
📁 verificador-velocidade
│── index.html
│── style.css
└── script.js
```

## ▶️ Como executar

1. Clone este repositório:

```bash
git clone https://github.com/seu-usuario/verificador-velocidade.git
```

2. Abra o arquivo `index.html` em qualquer navegador.

> **Não é necessário instalar dependências ou utilizar servidor.**

## 💻 Funcionamento

O usuário informa uma velocidade e clica no botão **Verificar**.

O sistema realiza as seguintes verificações:

- Campo vazio → solicita o preenchimento.
- Velocidade menor ou igual a **0 km/h** → informa que a velocidade é inválida.
- Velocidade até **60 km/h** → informa que está dentro do limite permitido.
- Velocidade acima de **60 km/h** → informa que o motorista foi multado por excesso de velocidade.

## 📸 Exemplo

| Velocidade | Resultado |
|------------|-----------|
| *(vazio)* | Preencha este campo. |
| -10 | Velocidade inválida! |
| 50 | Sua velocidade atual é de **50 km/h**. Dirija sempre com cinto de segurança. |
| 80 | Sua velocidade atual é de **80 km/h**. Você está **multado** por excesso de velocidade! |

## 📚 Objetivo

Este projeto foi desenvolvido para praticar conceitos de:

- Manipulação do DOM
- Eventos em JavaScript
- Estruturas condicionais (`if`, `else if` e `else`)
- Validação de entradas
- Alteração dinâmica de elementos HTML

## 📄 Licença

Este projeto foi desenvolvido para fins de estudo e aprendizado. Sinta-se à vontade para utilizá-lo e modificá-lo.
