#Pagina de doações de animais 
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ONG Patas de Amor | Site Completo</title>
    <link rel="stylesheet" href="css/style.css" />
    <script src="script.js" defer></script>
  </head>

  <body>
    <!-- ===== INÍCIO ===== -->
    <header>
      <nav>
        <h1>🐾 ONG Patas de Amor</h1>
        <ul class="menu">
          <li><a href="#inicio">Início</a></li>
          <li><a href="#sobre">Sobre</a></li>
          <li><a href="#projetos">Projetos</a></li>
          <li><a href="#cadastro">Inscreva-se</a></li>
        </ul>
      </nav>
    </header>

    <main id="inicio">
      <section class="hero">
        <div class="hero-texto">
          <h1>ONG Patas de Amor</h1>
          <p>
            Resgatar e cuidar de animais abandonados ou vítimas de maus-tratos é mais do que um ato de compaixão — é um compromisso com a vida, a dignidade e a esperança. Cada animal resgatado carrega consigo uma história de sofrimento, medo e abandono. Ao oferecer cuidados médicos, alimentação, abrigo seguro e, acima de tudo, carinho, devolvemos a esses seres a confiança no ser humano e a chance de recomeçar. Nosso trabalho vai além do resgate: buscamos reabilitar física e emocionalmente cada animal, preparando-o para encontrar um lar definitivo, onde será amado e respeitado. A cada adoção concretizada, celebramos não apenas uma nova família formada, mas também a vitória da empatia sobre o descaso.
            Essa missão é movida por um profundo respeito à vida e pela crença de que todos os animais merecem viver com dignidade, livres de dor e medo. 
            Através da conscientização, educação e ação direta, transformamos histórias de abandono em jornadas de amor e superação.
          </p>
          <a href="#sobre" class="btn">Nosso trabalho</a>
        </div>
      </section>

      <section class="destaques">
        <h2>Projetos em Destaque</h2>
        <div class="cartoes">
          <article class="cartao">
            <img
              src="https://fly.metroimg.com/upload/q_85,w_700/https://uploads.metroimg.com/wp-content/uploads/2024/05/17115222/Voluntarios-do-GRAD-fazem-resgate-de-animais-1.jpg"
              alt="Voluntário segurando um cachorro resgatado"
              loading="lazy"
            />
            <h3>Resgate e Reabilitação</h3>
            <p>
              Nossa equipe dedicada atua no resgate de animais em situação de risco,
              proporcionando cuidados veterinários e reabilitação para garantir seu bem-estar.
            </p>
          </article>

          <article class="cartao">
            <img
              src="https://lh5.googleusercontent.com/p/AF1QipO1SdbSdm7e_RumZRkZE0Ryg1WD8i5ozmz40r9X=w800-h500-k-no"
              alt="Cachorro adotado feliz ao lado de seu novo dono"
              loading="lazy"
            />
            <h3>Adoção Responsável</h3>
            <p>
              Promovemos a adoção responsável, conectando animais resgatados com lares amorosos,
              garantindo que cada adoção seja um compromisso sério e duradouro.
            </p>
          </article>

          <article class="cartao">
            <img
              src="https://i.pinimg.com/736x/24/de/f6/24def650f3905ee6b77174899ab9cb25.jpg"
              alt="cartaz de campanha educativa sobre cuidados com animais"
              width="350"
              loading="lazy"
            />
            <h3>Educação Comunitária</h3>
            <p>
              Realizamos campanhas educativas para conscientizar a comunidade sobre a importância
              do cuidado e respeito aos animais.
            </p>
          </article>
        </div>
      </section>
    </main>

    <!-- ===== SOBRE ===== -->
    <section id="sobre" class="sobre">
      <h1>Quem Somos</h1>
      <p>
        Desde 2015, a Patas de Amor vem escrevendo uma história de compaixão, 
        coragem e compromisso com os animais em situação de vulnerabilidade. 
        Nascemos do desejo profundo de transformar a realidade de cães e gatos abandonados, 
        vítimas de maus-tratos, negligência e indiferença.
      </p>

      <h2>Nossa Missão</h2>
      <p>
        Proteger e dar voz aos animais vítimas de maus-tratos, garantindo-lhes respeito e dignidade.
      </p>

      <h2>Nossos Valores</h2>
      <ul>
        <li>Amor e empatia pelos animais 🐾</li>
        <li>Transparência e responsabilidade</li>
        <li>Educação e conscientização social</li>
      </ul>

      <h2>Nosso Impacto</h2>
      <ul>
        <li>🐶 Mais de 1.200 animais resgatados desde 2015</li>
        <li>🏡 950 adoções responsáveis realizadas</li>
        <li>🎓 80 ações educativas em escolas e comunidades</li>
      </ul>

      <h2>Momentos que Tocam o Coração</h2>
      <div class="carrossel">
        <button class="anterior">❮</button>
        <div class="fotos">
          <img src="images/4.png" alt="Cão resgatado" width="300" />
          <img src="images/3.jpg" alt="Adoção feliz" width="300" />
          <img src="images/5.jpg" alt="Evento de conscientização" width="300" />
        </div>
        <button class="proximo">❯</button>
      </div>
    </section>

    <!-- ===== PROJETOS ===== -->
    <section id="projetos" class="projetos">
      <h1>Projetos</h1>

      <article class="projeto">
        <img src="images/7.jpg" alt="Veterinário cuidando de um cachorro" width="300" />
        <h2>Projeto Recomeço</h2>
        <p>
          Iniciativa dedicada à recuperação integral de animais vítimas de abandono e maus-tratos.
        </p>
      </article>

      <article class="projeto">
        <img src="images/6.jpg" alt="Evento de adoção" width="500" />
        <h2>Feiras de Adoção</h2>
        <p>
          Eventos mensais para encontrar lares amorosos e promover a guarda responsável.
        </p>
      </article>

      <article class="projeto">
        <img src="images/8.jpg" alt="Crianças aprendendo sobre respeito animal" width="500" />
        <h2>Educação Animal</h2>
        <p>
          Levamos palestras e oficinas educativas às escolas, ensinando empatia e respeito aos animais.
        </p>
      </article>
    </section>

    <!-- ===== CADASTRO ===== -->
    <section id="cadastro" class="cadastro">
      <h1>Inscrição em Projetos</h1>
      <p>Preencha o formulário abaixo para participar dos projetos da nossa ONG.</p>

      <form action="#" method="post" class="formulario">
        <fieldset>
          <legend>Dados Pessoais</legend>
          <label for="nome">Nome Completo:</label>
          <input type="text" id="nome" name="nome" required />

          <label for="email">E-mail:</label>
          <input type="email" id="email" name="email" required />

          <label for="cpf">CPF:</label>
          <input type="text" id="cpf" name="cpf" maxlength="14" oninput="aplicarMascara(this, 'cpf')" required />

          <label for="telefone">Telefone:</label>
          <input type="text" id="telefone" name="telefone" maxlength="15" oninput="aplicarMascara(this, 'tel')" required />

          <label for="nascimento">Data de Nascimento:</label>
          <input type="date" id="nascimento" name="nascimento" required />
        </fieldset>

        <fieldset>
          <legend>Endereço</legend>
          <label for="endereco">Endereço:</label>
          <input type="text" id="endereco" name="endereco" required />

          <label for="cep">CEP:</label>
          <input type="text" id="cep" name="cep" maxlength="9" oninput="aplicarMascara(this, 'cep')" required />

          <label for="cidade">Cidade:</label>
          <input type="text" id="cidade" name="cidade" required />

          <label for="estado">Estado:</label>
          <input type="text" id="estado" name="estado" maxlength="2" placeholder="UF" required />
        </fieldset>

        <fieldset>
          <legend>Seleção de Projeto</legend>
          <label for="projeto">Projeto de Interesse:</label>
          <select id="projeto" name="projeto" required>
            <option value="">Selecione...</option>
            <option value="resgate">Resgate de Animais</option>
            <option value="educacao">Educação Comunitária</option>
            <option value="doacao">Campanha de Doação</option>
            <option value="abrigo">Apoio ao Abrigo</option>
          </select>

          <label for="motivacao">Por que deseja participar?</label>
          <textarea id="motivacao" name="motivacao" rows="4" placeholder="Conte-nos o que te motiva..." required></textarea>
        </fieldset>

        <button type="submit">Enviar Inscrição</button>
      </form>
    </section>

    <!-- ===== RODAPÉ ===== -->
    <footer>
      <p>© 2025 ONG Patas de Amor — Unidos pelo amor e respeito aos animais.</p>
    </footer>

    <!-- ===== SCRIPT CARROSSEL ===== -->
    <script>
      const fotos = document.querySelector('.fotos');
      const imagens = document.querySelectorAll('.fotos img');
      let index = 0;

      document.querySelector('.proximo').addEventListener('click', () => {
        index = (index + 1) % imagens.length;
        fotos.style.transform = translateX(-${index * 300}px);
      });

      document.querySelector('.anterior').addEventListener('click', () => {
        index = (index - 1 + imagens.length) % imagens.length;
        fotos.style.transform = translateX(-${index * 300}px);
      });

      function aplicarMascara(input, tipo) {
        let valor = input.value.replace(/\D/g, "");
        if (tipo === "cpf") {
          valor = valor.replace(/(\d{3})(\d)/, "$1.$2");
          valor = valor.replace(/(\d{3})(\d)/, "$1.$2");
          valor = valor.replace(/(\d{3})(\d{1,2})$/, "$1-$2");
        } else if (tipo === "tel") {
          valor = valor.replace(/^(\d{2})(\d)/g, "($1) $2");
          valor = valor.replace(/(\d{4,5})(\d{4})$/, "$1-$2");
        } else if (tipo === "cep") {
          valor = valor.replace(/^(\d{5})(\d)/, "$1-$2");
        }
        input.value = valor;
      }
    </script>
  </body>
</html>
