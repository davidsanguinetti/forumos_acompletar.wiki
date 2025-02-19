
# **Documentação da API para Forumos Cloud**

## **URL Base**
```
https://api.forumos.cloud
```

## **Endpoints**

### **3. Listar Posts por ID do Post Pai**

### **Endpoint:** `/post/list/{id_parentpost}`
- **Método HTTP:** `GET`
- **Descrição:** Recupera uma lista de posts filhos (respostas) para um post pai específico.
- **Parâmetros de Caminho:**
  - `id_parentpost` (Opcional): O identificador único do post pai. Se omitido, deve retornar posts de nível superior (`id_parentpost = 0`).
    - **Tipo:** Inteiro
    - **Exemplo:** `/post/list/5`
- **Resposta:**
  - **Código HTTP:** `200 OK`
    - **Descrição:** Retorna uma lista de objetos `Post`.
    - **Corpo da Resposta (Exemplo):**
      ```json
      [
          {
              "id_post": 11,
              "titulo": "Resposta ao Post Pai",
              "mensagem": "Esta é a primeira resposta...",
              "autor": "Autor da Resposta",
              "id_parentpost": 5,
              "respostas": [],
              "timestamp": "2023-10-10T14:05:00Z"
          },
          {
              "id_post": 12,
              "titulo": "Outra Resposta ao Post Pai",
              "mensagem": "Esta é a segunda resposta...",
              "autor": "Outro Autor",
              "id_parentpost": 5,
              "respostas": [],
              "timestamp": "2023-10-10T14:10:00Z"
          }
      ]
      ```
  - **Código HTTP:** `500 Internal Server Error`
    - **Descrição:** Ocorreu um erro inesperado no servidor.

### **2. Criar Novo Post**
- **Endpoint:** `/post/novo`
- **Método HTTP:** `POST`
- **Descrição:** Cria um novo post.
- **Corpo da Requisição:**
  - **Tipo de Conteúdo:** `application/json`
  - **Campos Obrigatórios:**
    - `titulo`: Título do post.
      - **Tipo:** String
    - `mensagem`: Conteúdo do post.
      - **Tipo:** String
    - `autor`: Autor do post.
      - **Tipo:** String
    - `id_parentpost`: Identificador do post pai. Use `0` para posts de nível superior.
      - **Tipo:** Inteiro
  - **Exemplo:**
    ```json
    {
        "titulo": "Novo Título",
        "mensagem": "Conteúdo do novo post...",
        "autor": "Nome do Autor",
        "id_parentpost": 5
    }
    ```
- **Resposta:**
  - **Código HTTP:** `200 OK`
    - **Descrição:** Retorna o identificador único (`id_post`) do post criado.
    - **Corpo da Resposta (Exemplo):**
      ```json
      15
      ```
  - **Código HTTP:** `500 Internal Server Error`
    - **Descrição:** Ocorreu um erro inesperado no servidor.

### **3. Obter Post por ID**
- **Endpoint:** `/post/id/{id}`
- **Método HTTP:** `GET`
- **Descrição:** Recupera um post específico e suas respostas.
- **Parâmetros de Caminho:**
  - `id` (Obrigatório): O identificador único do post.
    - **Tipo:** Inteiro
    - **Exemplo:** `/post/id/10`
- **Resposta:**
  - **Código HTTP:** `200 OK`
    - **Descrição:** Retorna o objeto `Post` com suas respostas.
    - **Corpo da Resposta (Exemplo):**
      ```json
      {
          "id_post": 10,
          "titulo": "Título do Post",
          "mensagem": "Conteúdo do post...",
          "autor": "Autor do Post",
          "id_parentpost": 5,
          "respostas": [
              {
                  "id_post": 15,
                  "titulo": "Resposta ao Post",
                  "mensagem": "Esta é uma resposta ao post...",
                  "autor": "Autor da Resposta",
                  "id_parentpost": 10
              }
          ],
          "timestamp": "2023-10-10T14:00:00Z"
      }
      ```
  - **Código HTTP:** `500 Internal Server Error`
    - **Descrição:** Ocorreu um erro inesperado no servidor.

---

## **Modelos de Dados**

### **Post**
- **Campos:**
  - `id_post`: Identificador único do post.
    - **Tipo:** Inteiro
  - `titulo`: Título do post.
    - **Tipo:** String
  - `mensagem`: Conteúdo do post.
    - **Tipo:** String
  - `autor`: Autor do post.
    - **Tipo:** String
  - `id_parentpost`: Identificador do post pai. Use `1` para posts de nível superior.
    - **Tipo:** Inteiro
  - `respostas`: Lista de respostas ao post.
    - **Tipo:** Array de objetos `Post`
  - `timestamp`: Data e hora da criação do post no formato ISO 8601.
    - **Tipo:** String

