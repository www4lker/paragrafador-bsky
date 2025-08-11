# Paragrafador para Bluesky

Um app React simples que divide textos longos em segmentos ideais para postagens no Bluesky (ou outras redes sociais com limite de caracteres).
Ele garante que as divisões respeitem palavras inteiras e quebras naturais (espaços ou pontuação), e permite adicionar sufixos como **reticências** ou **contador sequencial**.

---

## ✨ Funcionalidades

* Divide automaticamente textos em blocos de **250–300 caracteres**.
* Evita cortar palavras pela metade.
* Procura quebras naturais em espaços ou pontuação (`.`, `,`, `;`).
* Adiciona:

  * **Reticências** (...) no final de cada parágrafo, exceto no último.
  * **Contador** no formato `1/5`, `2/5` etc.
* Contadores de:

  * Total de caracteres do texto original.
  * Número de parágrafos processados.
* Botões para:

  * Copiar resultado para a área de transferência.
  * Fazer download como `.txt`.
  * Limpar texto.
* Feedback visual ao copiar.

---

## 🚀 Como usar

1. **Cole** o texto original no campo **Texto Original**.
2. Escolha o **modo de sufixo** (reticências ou contador).
3. Clique em **Processar Texto**.
4. O resultado aparecerá no campo **Texto Processado**.
5. Use os botões para:

   * **Copiar Resultado**
   * **Baixar como arquivo**
   * **Limpar tudo**

---

## 🛠 Tecnologias utilizadas

* [React](https://reactjs.org/)
* [Tailwind CSS](https://tailwindcss.com/)
* [lucide-react](https://lucide.dev/) — ícones

---

## 📦 Instalação e execução

```bash
# Clone o repositório
git clone https://seu-repositorio.git
cd paragrafador-bluesky

# Instale as dependências
npm install

# Execute o projeto
npm run dev
```

Abra no navegador:

```
http://localhost:5173
```

---

## 📄 Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

---

## 🖋 Autor

Feito por **walker.eco.br (com ajuda do claude e chatgpt)** 