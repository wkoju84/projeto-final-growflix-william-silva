O checklist está dividido em categorias que abrangem desde a organização do projeto até a implementação técnica da lógica.

### **1\. Requisitos Obrigatórios de Entrega**

* \[ x \] O repositório no GitHub está configurado como **Público**?  
* \[ \] Foi realizado o **Deploy** funcional no GitHub Pages ou Vercel?  
* \[ \] O projeto foi enviado via formulário oficial contendo os dois links (Repositório e Deploy)?

### **2\. Arquitetura e Organização de Pastas**

* \[ x \] Os arquivos **HTML** (`index.html` e `home.html`) estão localizados na **raiz do projeto**?  
* \[ x \] A estrutura de pastas segue o padrão exigido?  
  * `assets/images` (para imagens oficiais).  
  * `assets/libs/bootstrap-5.3.0` (biblioteca local).  
  * `css/` (arquivos de estilo).  
  * `js/` (arquivos de script).  
* \[ x \] O **Bootstrap (versão 5.3+)** foi baixado e incluído **localmente**, sem o uso de links CDN?

### **3\. Interface e Layout (HTML/CSS/Bootstrap)**

* \[ \] O layout reproduz **fielmente** o design proposto para o Growflix?  
* \[ \] Foram utilizadas as **imagens oficiais** disponibilizadas para download?  
* \[ \] O site é **responsivo**, utilizando corretamente o *Grid System*, *Breakpoints* e *Containers* do Bootstrap?  
* \[ \] O código HTML utiliza **tags semânticas** (como `<header>`, `<footer>`, `<section>`) para melhor acessibilidade e SEO?  
* \[ \] Foram aplicadas propriedades de estilização avançada, como **Variáveis CSS** ou **Animações** (@keyframes), quando pertinente?

### **4\. Lógica de Programação e DOM (JavaScript)**

* \[ \] Os vídeos na página `home.html` são gerados **dinamicamente via JavaScript**? (Requisito: proibido vídeos estáticos no HTML)  
* \[ \] Existe um **array de objetos** para armazenar os dados dos vídeos?  
* \[ \] Cada objeto de vídeo possui as propriedades obrigatórias: `img`, `title`, `link` e `category`?  
* \[ \] A lógica de **filtragem por categoria** funciona corretamente? (Ex: vídeos da categoria "webinar" aparecem apenas na seção correspondente)  
* \[ \] O código faz uso correto de **métodos de manipulação do DOM** para capturar, criar e inserir elementos?

### **5\. Qualidade do Código (Boas Práticas)**

* \[ \] As variáveis foram declaradas utilizando `let` ou `const` adequadamente, respeitando os **escopos de bloco**?  
* \[ \] O código utiliza **métodos nativos de array** (como `forEach`, `map` ou `filter`) para manipular a lista de vídeos?  
* \[ \] As funções estão bem estruturadas (nomeadas ou arrow functions) e seguem padrões de **limpeza e legibilidade**?  
* \[ \] O código está livre de erros graves no console e possui um tratamento básico de lógica?
