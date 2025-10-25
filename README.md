# **📚 Chatbot de Pesquisa \- RAG Baseado em Documentos (PDF/TXT)**

Este projeto demonstra a construção de um sistema de **Recuperação Aumentada de Geração (RAG \- Retrieval-Augmented Generation)** utilizando a inteligência artificial generativa do Google Gemini. O objetivo é criar um chatbot que responde a perguntas com base **estritamente** no conteúdo de documentos específicos (como artigos científicos, relatórios ou TCCs), mitigando o problema das "alucinações" em Large Language Models (LLMs) genéricos.

O sistema indexa o conhecimento dos documentos em um banco de dados vetorial e utiliza este índice para fornecer o contexto relevante ao LLM, garantindo respostas factuais e rastreáveis.

## **🚀 Tecnologias e Arquitetura**

| Categoria | Tecnologia/Framework | Função no Projeto |
| :---- | :---- | :---- |
| **LLM & Embeddings** | Google Gemini (SDK) | Geração de respostas contextuais (gemini-2.5-flash) e vetores de texto (text-embedding-004). |
| **Pipeline RAG** | LangChain | Framework para orquestrar o pipeline de processamento, chunking e busca. |
| **Vector Store** | ChromaDB | Banco de dados vetorial leve, usado para indexar os embeddings dos documentos. |
| **Interface** | Streamlit | Criação da interface de chat interativa para demonstração. |
| **Pré-processamento** | PyPDFLoader/TextLoader | Carregamento dos dados a partir de arquivos PDF ou TXT. |

## **🛠️ Instalação e Configuração**

### **Pré-requisitos**

* Python 3.8+  
* Chave de API do Google Gemini (Obtenha [aqui](https://ai.google.dev/gemini-api/docs/api-key)).

### **Passos de Configuração**

1. **Clone o Repositório:**  
   git clone \[https://github.com/SEU\_USUARIO/NOME\_DO\_REPOSITORIO.git\](https://github.com/SEU\_USUARIO/NOME\_DO\_REPOSITORIO.git)  
   cd NOME\_DO\_REPOSITORIO

2. **Instale as Dependências:**  
   pip install \-r requirements.txt

3. Configure a Chave API:  
   É obrigatório definir sua chave de API do Gemini como uma variável de ambiente antes de executar o script.  
   **Linux/macOS:**  
   export GEMINI\_API\_KEY="SUA\_CHAVE\_AQUI"

   **Windows (CMD):**  
   set GEMINI\_API\_KEY="SUA\_CHAVE\_AQUI"

## **📂 Estrutura de Documentos**

1. Crie a pasta inputs/.  
2. Coloque seus documentos (.pdf ou .txt) dentro desta pasta.  
3. O script main.py está configurado inicialmente para usar o arquivo de exemplo ./inputs/artigos\_tcc.txt. **Preencha este arquivo** com sentenças que simulem o conteúdo do seu TCC para testes.

## **🏃 Como Executar o Chatbot**

Execute o script principal usando o Streamlit para iniciar a interface interativa.

streamlit run main.py

O Streamlit abrirá automaticamente uma interface web no seu navegador (geralmente em http://localhost:8501), onde o processo de carregamento, indexação e o chat interativo serão exibidos.

## **💡 Insights e Aprendizados**

### **A Importância do Chunking**

A divisão do texto em pedaços (chunks) é a etapa mais crítica. Se o chunk for muito grande, ele pode conter ruído irrelevante, confundindo o LLM. Se for muito pequeno, pode quebrar o contexto de uma ideia principal.

* **Estratégia Adotada:** Utilize o RecursiveCharacterTextSplitter com tamanho de 1000 tokens e 200 de overlap.  
* **Resultado:** O overlap garante que sentenças cruciais nas fronteiras dos chunks não percam seu contexto, melhorando a qualidade da busca vetorial.

### **Busca Vetorial e Embeddings**

Os Embeddings são o coração da busca semântica. Ao usar o modelo text-embedding-004 do Google, o sistema consegue entender o *significado* por trás da pergunta do usuário (ex: "o que é RAG?") e não apenas por palavras-chave, localizando os trechos mais relevantes do TCC.

### **RAG como Solução para Alucinações**

O maior diferencial deste projeto é a arquitetura RAG. Em vez de perguntar a um LLM genérico (que pode "alucinar" ou inventar dados), forçamos o modelo Gemini a responder **apenas** com base no contexto recuperado. Isso transforma o LLM de um gerador de conteúdo para um **resumidor e analista de documentos factuais**.

### **Possibilidades Futuras**

Este projeto pode ser expandido para:

1. **Suporte a Múltiplos Arquivos:** Adaptar o load\_and\_process\_documents para iterar sobre todos os arquivos na pasta inputs/.  
2. **Criação de Fontes (Citações):** Melhorar a exibição da fonte de cada chunk recuperado (ex: "Artigo X, Página 5") para rastreabilidade total.

**Exemplo de Screenshot do Chatbot em Funcionamento** (Inclua aqui um print de tela do seu Streamlit)
