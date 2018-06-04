# Arquitetura do Sistema

## Framework adotado
O AgroTur é desenvolvido sobre o Laravel, um framework PHP para aplicações Web que segue o padrão MVC. O Laravel é versátil e robusto. Possui uma sintaxe simples e concisa, um sistema modular com gerenciador de dependências dedicado, várias formas de acesso a bancos de dados relacionais e utilitários para o auxílio no desenvolvimento e manutenção de sistemas. Ele é o framework web mais usado atualmente.


### Padrão MVC no Laravel
![MVC no Laravel](https://github.com/AlanaTenorio/Agrotur/blob/master/Wiki/Imagens/Arquitetura/MVC%20laravel.jpg)

O MVC (Model-View-Controller) é um padrão de arquitetura de software que possibilita a separação de um projeto em camadas: Modelo (Model), Visão (View) e Controlador (Controller). Isto é feito para separar representações internas de informação das maneiras como essa informação é apresentada ao e recebida pelo usuário. O que permite reúso eficiente de código e desenvolvimento paralelo. No Laravel as camadas são utilizadas da seguinte forma:

**Modelo:** Responsável pela lógica, representa e manipula dados seguindo as regras do negócio. O modelo encapsula o estado e comportamento da aplicação, além de ser a interface entre a aplicação e os dados. O Laravel utiliza o Eloquent ORM para se comunicar com o banco de dados. O Eloquent é uma ferramenta que traz funcionalidades para a inserção, atualização, busca e exclusão facilitadas de registros. ORM (Object Ralational Mapper) é uma técnica de mapeamento que permite relacionar objetos com os dados que eles representam, permitindo o seu armazenamento no banco de dados. Essa é uma técnica muito utilizada e que tem crescido ultimamente por proporcionar muito maior produtividade quando comparada às outras técnicas.

**Visão:** Apresenta informação ao usuário, é a interface de representação do modelo. No Laravel é utilizada a Blade Engine, um sistema de templates que traz uma gama de ferramentas para a criação rápida de interfaces bonitas e funcionais, além de buscar ajudar a evitar duplicação de código.

**Controlador:** O controlador responde as entradas do usuário e realiza interações nos objetos do modelo de dados. O controlador recebe a entrada, podendo então validá-la e então a passar ao modelo.

**Roteamento:** O Laravel possui um sistema que permite mapear rapidamente rotas com o controlador. Elas podem ser separadas em rotas de API e da Web.

Alternativamente, ler [isto](https://www.linkedin.com/pulse/why-laravel-mvc-framework-you-should-forget-kali-dass/) e [isto](https://laracasts.com/discuss/channels/laravel/what-is-the-actual-laravel-architecture-is-it-realy-mvc-architecture?page=1) a respeito de como o Laravel não é exatamente um framework MVC e de como o MVC não é o bastante para englobar todos os aspectos de um sistema Web moderno.
