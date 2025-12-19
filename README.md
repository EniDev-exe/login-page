# 🛒 Login Page - Figma to Code

![Preview do Projeto](./assets/preview.png)

Este projeto é um estudo prático de desenvolvimento **Front-end**, onde transformei um design profissional do **Figma** em uma página de login funcional. Como estudante de ADS (Análise e Desenvolvimento de Sistemas), o foco principal foi aplicar conceitos de **Pixel Perfect**, garantindo que a implementação final fosse fiel ao design proposto.

---

## 🚀 Tecnologias e Conceitos Aplicados

- **HTML5 Semântico:** Estruturação de formulário focada em organização e semântica.
- **CSS3 Moderno:**
  - **Flexbox:** Utilizado para centralização absoluta do formulário no viewport (`min-height: 100vh`).
  - **Background Management:** Manipulação de múltiplas camadas de fundo e redimensionamento (`background-size: cover`).
  - **Pseudo-classes & Elementos:** Estilização refinada de `::placeholder` e estados de `:hover`.
- **Tipografia:** Integração via Google Fonts da família _Montserrat_, utilizando diferentes pesos (font-weight).

---

## 🛠️ Destaques Técnicos

Neste projeto, resolvi desafios específicos de interface utilizando boas práticas de CSS:

### 1. Interface Limpa com Ícones Internos

Para manter o HTML semântico e limpo, os ícones de **usuário** e **cadeado** não foram inseridos como tags de imagem, mas sim como `background-image` dentro do próprio `<input>`.

- **Técnica:** Foi utilizado `padding-left: 50px` para deslocar o texto e `background-position` para fixar o ícone no início do campo.

### 2. Feedback Visual (UX)

Todos os elementos clicáveis e campos de entrada possuem transições suaves (`transition: 0.2s`) e mudanças de borda no estado de foco/hover, melhorando a experiência de uso e a percepção de interatividade.

### 3. Box Model e Box-Sizing

Utilizei a regra universal `box-sizing: border-box`, garantindo que paddings e bordas não alterem o tamanho real dos elementos de 300px, facilitando o cálculo de layout fiel ao Figma.

---

## 🎨 Design Reference

O layout seguiu rigorosamente as especificações de:

- **Cores:** Paleta de tons azulados e branco translúcido.
- **Espaçamento:** Margens verticais consistentes para garantir a hierarquia visual.
- **Botões:** Estilização de botões com remoção de bordas padrão e aplicação de `box-shadow`.

---

## 🔧 Como Visualizar o Projeto

1.  Faça o clone deste repositório:
    ```bash
    git clone [https://github.com/EniDev-exe/login-page.git](https://github.com/EniDev-exe/login-page.git)
    ```
2.  Navegue até a pasta do projeto.
3.  Abra o arquivo `index.html` em qualquer navegador.

---

## 👨‍💻 Autor

**Enivaldo Oliveira**
_Estudante de Análise e Desenvolvimento de Sistemas 3/5_

---

> Projeto desenvolvido para fins de estudo e prática de CSS Avançado.

---

> Link do projeto público no Figma: [Toque aqui](https://www.figma.com/design/HSbRjguom0NIYbhqUUSjST/Login-Page-design--Community-?node-id=0-1&p=f&t=KQ27BdeQEWNwPOrz-0)
