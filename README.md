<div>  

  <h1 align="center"> Danilo Vieira Costa </h1>

  ## Sobre mim

<div >
  <div>
 <img align="right" style="float: right; margin: 10px;" src="https://github-readme-stats-fast.vercel.app/api/top-langs?username=DaniloVieiraCosta1729&layout=compact&theme=radical" />   
<p>Sou formado em engenharia mecânica, mas busco migrar para o ensino de matemática. Acho computação e programação interessantes e por isso, de vez em quando, eu continuo adicionando conteúdo nesse site.</p>
</div>

  ## Interesses
  
  Em 2025, explorei mais ou menos bem a área de sistemas, tendo criado alguns mini-projetos pessoais com as linguagens C, Assembly x86-64, C++. Já em 2026, eu acabei usando muito a linguagem C, mas testei um pouco Fortran e LEAN. A razão de explorar LEAN é ter uma linguagem funcional pura para trabalhar com programação funcional e também para usar na minha carreira profissional no futuro, como professor de matemática. Estou trabalhando em alguns projetos em 2026 como aplicativo de cadernos onde é possível escrever equações, desenhar, adicionar imagens e usar uma repl que permite gerar gráfico de funções, pesquisar algo com regex em vários cadernos etc. Esse ainda está em desenvolvimento, mas devo terminar a versão mínima em breve. Ele está sendo feito com c (servidor + api sqlite), assembly para algumas funções onde a implementação em assembly é bem direta e fácil, como em funções que trabalham sobre strings, e a stack básica da web (js, css, html).
  Eu já fiz uma versão desse projeto, mas essa versão antiga que eu fiz é consideravelmente mais simples e eu havia feito com node.js (para entender o básico de node) e ela consiste apenas dos cadernos em si e não envolve os programas extras para parsing e produção de gráficos e nem banco de dados. 

  Entre os mini-projetos feitos em 2025 estão:

  - Um event-system em C, usando ponteiros e filas para criar a lógica de inscrição (não cheguei a implementar eventos de mais baixo nível, mas pretendo aprender a capturar eventos gerados por hardware interrupt, como eventos de mouse e teclado); 

  - Uma single page application com back-end em C e front-end com Javascript, CSS, HTML, usando SQLite para registrar contas (usei o ngrok inicialmente para deixá-lo online e atualmente consigo disponibilizá-lo com o tunelamento da Cloudflare também); 

  - Um aplicativo usando o padrão de projeto ECS com archetypes em C++, sendo esse um projeto que consiste de um parser e um módulo com SFML que renderiza círculos e retângulos em uma janela, com velocidades, posições etc. definidos por um arquivo .txt.

  - Uma Web API que recebe um JSON com um endereço e retorna um JSON com o endereço recebido e uma versão do mesmo endereço, mas sanitizado. O sanitizador foi feito em Assembly e o back-end em C, tendo o back-end uma evolução em comparação ao projeto da single page, pois usa select para multiplexação de I/O, enquanto a single page apenas tratava uma requisição por vez. (**Select** ainda é péssimo, mas estou aprendendo epoll para o próximo projeto, o que deve me ajudar a atingir uma performance e escalabilidade equiparáveis à de frameworks profissionais).

  ## Experiência

  Eu nunca trabalhei com programação, mas no meu trabalho atual, auxiliar técnico de impressão 3D, tive algumas experiências com programação, tendo, por exemplo, modificado o firmware Marlin para aceitar uma mesa de impressão maior, bem como adição de campos no menu para funções de pré-aquecer da impressora. Além disso, fui apresentado ao n8n, que é um software orientado a eventos capaz de coordenar milhares de APIs para resolver problemas de automação. Com o n8n e o Cloudflare, eu fui capaz de criar um chatbot para responder a um chat no Telegram. Olhando a documentação do Gemini, acredito que eu seja capaz de criar um chatbot sem usar n8n como intermediário, sendo isso algo que vou implementar em um projeto pessoal que ainda estou desenvolvendo.

  ## Projetos Citados

  #### ECS com C++ e Render com SFML

  <img width="1433" height="678" alt="Captura de tela 2026-02-28 192755" src="https://github.com/user-attachments/assets/eb3af2b1-50f1-41fc-94a0-4cba3178f166" />

  video: https://youtu.be/0PSzIIVQjks

  

  link: https://github.com/DaniloVieiraCosta1729/COMP_4300_GAME_PROGRAMMING_CPP/tree/main/lec05/Improving_assessment1

  #### Single Page Application em C, SQLite, JS, HTML e CSS

  <img width="1368" height="909" alt="Captura de tela 2026-02-21 211521" src="https://github.com/user-attachments/assets/9f7794ab-ee4b-493f-beac-891670b72e0a" />

  video: https://youtu.be/2013QoGVMKA

  

  link: https://github.com/DaniloVieiraCosta1729/NASM/tree/main/ex_guanabara_assembly/Ex07_EasyMode

  #### API para sanitização de texto (sanitização em assembly + network em c)

  <img width="889" height="655" alt="image" src="https://github.com/user-attachments/assets/c95ae801-d6df-4895-b18a-29af94034c24" />

  video: https://youtu.be/hhfp7_hMmAI

  link: https://github.com/DaniloVieiraCosta1729/test_dev_C

  #### Event-System com ponteiros e filas

  <img width="838" height="763" alt="image" src="https://github.com/user-attachments/assets/7300cf5c-776a-4420-8f36-52f15a3d4ad9" />

  video: https://youtu.be/5pluUy8Yf6E

  link: https://github.com/DaniloVieiraCosta1729/C-language/tree/master/Exploration/Events

</div> 

<br> 

