# Tela inicial

``` Dart
import 'package:flutter/material.dart';
import 'dart:async';
import 'package:tccs/tl_historia.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  static const String _title = 'LEAP QUEST';

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: _title,
      home: MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({Key? key}) : super(key: key);

  @override
  _MyHomePageState createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  late Timer _timer;

  @override
  void initState() {
    super.initState();
    _startTimer();
  }

  void _startTimer() {
    _timer = Timer(const Duration(seconds: 3), _navigateToDica);
  }

  void _navigateToDica() {
    Navigator.pushReplacement(
      context,
      PageRouteBuilder(
        pageBuilder: (context, animation, secondaryAnimation) => tl_historia(),
        transitionsBuilder: (context, animation, secondaryAnimation, child) {
          const begin = Offset(0.0, 1.0); // Começando de baixo
          const end = Offset.zero; // Posição final
          const curve = Curves.easeInOut;

          var tween =
              Tween(begin: begin, end: end).chain(CurveTween(curve: curve));
          var offsetAnimation = animation.drive(tween);

          return SlideTransition(
            position: offsetAnimation,
            child: child,
          );
        },
      ),
    );
  }

  @override
  void dispose() {
    _timer.cancel(); // Cancela o timer se a tela for descartada
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color.fromRGBO(27, 78, 125, 1),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Image.asset(
              'assets/icon/1.png',
              width: 400,
              height: 400,
            ),
          ],
        ),
      ),
      bottomNavigationBar: const BottomAppBar(
        color: Color.fromRGBO(27, 78, 125, 1),
        child: Center(
          child: Text(
            'LEAP QUEST',
            textAlign: TextAlign.center,
            style: TextStyle(
              fontSize: 43,
              fontWeight: FontWeight.bold,
              color: Colors.white,
            ),
          ),
        ),
      ),
    );
  }
}
```

- **implementa uma tela inicial com um splash screen. Após 3 segundos, ela navega para outra tela com uma animação de transição em slide.**

# Tela Cenarios

``` Dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:tccs/classes.dart';
import 'package:tccs/tl_desenvolvedores.dart';
import 'package:tccs/tl_dica.dart';
import 'package:tccs/tl_historia.dart';
import 'package:tccs/tl_personagem.dart';
import 'package:tccs/tl_trilha.dart';

class tl_cenario extends StatefulWidget {
  tl_cenario({super.key});

  @override
  State<tl_cenario> createState() => _cenario();
}

class _cenario extends State<tl_cenario> {
  int index = 0;
  List<cenarioClass> tlcenario = [
    const cenarioClass(
      'assets/img/rodovia.png',
      'O Local inicial, onde o protagonista acha os primeiros rastros do artefato. ',
    ),
    const cenarioClass(
      'assets/img/rio.png',
      'Faça saltos em pedras e em troncos, pegue as reliquias e entre na gruta',
    ),
    const cenarioClass(
      'assets/img/labirinto.png',
      'Se equilibre nos troncos e siga os simbolos para passar de fase. ',
    ),
    const cenarioClass(
      'assets/img/cidadela.png',
      'Seja mais rapido do que o ZibZib e pegue a reliquia. ',
    ),
    const cenarioClass(
      'assets/img/fronteira_final.png',
      'Recupere a reliquia e encontre uma saida.',
    ),
  ];

  void avancarcenario() {
    setState(() {
      index = (index + 1) % tlcenario.length;
    });
  }

  void voltarcenario() {
    setState(() {
      index = (index - 1 + tlcenario.length) % tlcenario.length;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color.fromARGB(255, 42, 52, 94),
      appBar: AppBar(
        leading: imagem(name: 'assets/icon/1.png'),
        title: const Text('LEAP QUEST',
            style: TextStyle(
              fontSize: 40,
              color: Colors.white,
              fontFamily: 'MotterCorpusStd-Regular',
              fontWeight: FontWeight.w700,
            )),
        backgroundColor: Colors.transparent,
        centerTitle: true,
      ),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('CENÁRIO',
              style: TextStyle(
                fontSize: 30,
                color: Colors.white,
                fontFamily: 'MotterCorpusStd-Regular',
                fontWeight: FontWeight.w700,
              )),
          CarouselSlider.builder(
            itemCount: tlcenario.length,
            itemBuilder: (BuildContext context, int index, int realIndex) {
              return Container(
                margin: const EdgeInsets.all(20),
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [Color(0xff62073e), Color(0xff2667a4)],
                    stops: [0.25, 0.75],
                    begin: Alignment.bottomCenter,
                    end: Alignment.topCenter,
                  ),
                  borderRadius: BorderRadius.circular(15),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.2),
                      spreadRadius: 5,
                      blurRadius: 10,
                      offset: const Offset(0, 3),
                    ),
                  ],
                ),
                child: Column(
                  children: [
                    Image.asset(
                      tlcenario[index].img,
                      height: 250,
                      width: 250,
                      fit: BoxFit.contain,
                    ),
                    const SizedBox(height: 10),
                    Text(
                      tlcenario[index].descricao,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontWeight: FontWeight.w700,
                          fontSize: 16,
                          color: Colors.white),
                      textAlign: TextAlign.justify,
                    ),
                  ],
                ),
              );
            },
            options: CarouselOptions(
              height: 450,
              enlargeCenterPage: true,
              autoPlay: false,
              aspectRatio: 16 / 9,
              enableInfiniteScroll: true,
              viewportFraction: 0.8,
              onPageChanged: (index, reason) {
                setState(() {
                  this.index = index;
                });
              },
            ),
          ),
          const SizedBox(height: 15),
          Container(
            margin: const EdgeInsets.symmetric(horizontal: 20),
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              gradient: const LinearGradient(
                colors: [Color(0xff62073e), Color(0xff2667a4)],
                stops: [0.25, 0.75],
                begin: Alignment.bottomCenter,
                end: Alignment.topCenter,
              ),
              borderRadius: BorderRadius.circular(10),
              boxShadow: [
                BoxShadow(
                  color: Colors.black.withOpacity(0.2),
                  spreadRadius: 3,
                  blurRadius: 5,
                  offset: const Offset(0, 2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_personagem()));
                    }
                  },
                  child: Image.asset('assets/icon/Controle(jogo).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => tl_dica(),
                        ));
                  },
                  child: Image.asset('assets/icon/Lampada(dica).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(builder: (context) => tl_historia()));
                  },
                  child: Image.asset('assets/icon/Livro(historia).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_cenario()));
                    }
                  },
                  child: Image.asset('assets/icon/Mapa(fases).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(context,
                          MaterialPageRoute(builder: (context) => tl_trilha()));
                    }
                  },
                  child: Image.asset('assets/icon/Musica(trilha).png',
                      width: 50, height: 50),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget imagem({required String name}) {
    return GestureDetector(
        onTap: () {
          Navigator.push(context,
              MaterialPageRoute(builder: (context) => tl_desenvolvedores()));
        },
        child: Image.asset(
          name,
          height: 400,
          width: 400,
        ));
  }
}
```

- **Esse código implementa uma tela em Flutter chamada tl_cenario. Essa tela utiliza um carrossel de cenários CarouselSlider para mostrar diferentes imagens com descrições, permitindo navegar entre elas com gestos de deslizar. Além disso, há um menu interativo na parte inferior da tela para acessar diferentes páginas do aplicativo.**

# Tela das dicas

``` Dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:tccs/classes.dart';
import 'package:tccs/tl_cenario.dart';
import 'package:tccs/tl_desenvolvedores.dart';
import 'package:tccs/tl_historia.dart';
import 'package:tccs/tl_personagem.dart';
import 'package:tccs/tl_trilha.dart';

class tl_dica extends StatefulWidget {
  tl_dica({super.key});

  @override
  State<tl_dica> createState() => _dica();
}

class _dica extends State<tl_dica> {
  int index = 0;
  List<dicaClass> tldicas = [
    const dicaClass(
      'assets/img/fase1.png',
      'Dica 1',
      'Evite os carros na rodovia! Mantenha-se atento para não ser atropelado.',
    ),
    const dicaClass(
      'assets/img/fase2.png',
      'Dica 2',
      'Use os troncos para atravessar o rio. Mas cuidado, alguns podem afundar.',
    ),
    const dicaClass(
      'assets/img/fase3.png',
      'Dica 3',
      'Mantenha-se equilibrado nos troncos.',
    ),
    const dicaClass(
      'assets/img/fase4.png',
      'Dica 4',
      'Preste atenção nos inimigos e corra!',
    ),
    const dicaClass(
      'assets/img/DFase5.png',
      'Dica 5',
      'Pegue a reliquia, evite os aliens e corra para a nave!',
    ),
  ];

  void avancarDica() {
    setState(() {
      index = (index + 1) % tldicas.length;
    });
  }

  void voltarDica() {
    setState(() {
      index = (index - 1 + tldicas.length) % tldicas.length;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color.fromARGB(255, 42, 52, 94),
      appBar: AppBar(
        leading: imagem(name: 'assets/icon/1.png'),
        title: const Text('LEAP QUEST',
            style: TextStyle(
              fontSize: 40,
              color: Colors.white,
              fontFamily: 'MotterCorpusStd-Regular',
              fontWeight: FontWeight.w700,
            )),
        backgroundColor: Colors.transparent,
        centerTitle: true,
      ),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('DICAS',
              style: TextStyle(
                fontSize: 30,
                color: Colors.white,
                fontFamily: 'MotterCorpusStd-Regular',
                fontWeight: FontWeight.w700,
              )),
          CarouselSlider.builder(
            itemCount: tldicas.length,
            itemBuilder: (BuildContext context, int index, int realIndex) {
              return Container(
                margin: const EdgeInsets.all(20),
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [Color(0xff62073e), Color(0xff2667a4)],
                    stops: [0.25, 0.75],
                    begin: Alignment.bottomCenter,
                    end: Alignment.topCenter,
                  ),
                  borderRadius: BorderRadius.circular(15),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.2),
                      spreadRadius: 5,
                      blurRadius: 10,
                      offset: const Offset(0, 3),
                    ),
                  ],
                ),
                child: Column(
                  children: [
                    Image.asset(
                      tldicas[index].img,
                      height: 250,
                      width: 250,
                      fit: BoxFit.contain,
                    ),
                    const SizedBox(height: 10),
                    Text(
                      tldicas[index].titulo,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontWeight: FontWeight.w700,
                          fontSize: 20,
                          color: Colors.white),
                      textAlign: TextAlign.center,
                    ),
                    const SizedBox(height: 10),
                    Text(
                      tldicas[index].descricao,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontSize: 16,
                          color: Colors.white),
                      textAlign: TextAlign.justify,
                    ),
                  ],
                ),
              );
            },
            options: CarouselOptions(
              height: 450,
              enlargeCenterPage: true,
              autoPlay: false,
              aspectRatio: 16 / 9,
              enableInfiniteScroll: true,
              viewportFraction: 0.8,
              onPageChanged: (index, reason) {
                setState(() {
                  this.index = index;
                });
              },
            ),
          ),
          const SizedBox(height: 15),
          Container(
            margin: const EdgeInsets.symmetric(horizontal: 20),
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              gradient: const LinearGradient(
                colors: [Color(0xff62073e), Color(0xff2667a4)],
                stops: [0.25, 0.75],
                begin: Alignment.bottomCenter,
                end: Alignment.topCenter,
              ),
              borderRadius: BorderRadius.circular(10),
              boxShadow: [
                BoxShadow(
                  color: Colors.black.withOpacity(0.2),
                  spreadRadius: 3,
                  blurRadius: 5,
                  offset: const Offset(0, 2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_personagem()));
                    }
                  },
                  child: Image.asset('assets/icon/Controle(jogo).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => tl_dica(),
                        ));
                  },
                  child: Image.asset('assets/icon/Lampada(dica).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(builder: (context) => tl_historia()));
                  },
                  child: Image.asset('assets/icon/Livro(historia).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_cenario()));
                    }
                  },
                  child: Image.asset('assets/icon/Mapa(fases).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(context,
                          MaterialPageRoute(builder: (context) => tl_trilha()));
                    }
                  },
                  child: Image.asset('assets/icon/Musica(trilha).png',
                      width: 50, height: 50),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget imagem({required String name}) {
    return GestureDetector(
        onTap: () {
          Navigator.push(context,
              MaterialPageRoute(builder: (context) => tl_desenvolvedores()));
        },
        child: Image.asset(
          name,
          height: 400,
          width: 400,
        ));
  }
}
```
- **Esse código define a tela tl_dica, que exibe um conjunto de dicas relacionadas às fases do jogo Leap Quest. A funcionalidade principal é um carrossel interativo, complementado por um menu inferior para navegar entre outras telas do aplicativo.**

# Tela História

``` Dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:tccs/classes.dart';
import 'package:tccs/tl_cenario.dart';
import 'package:tccs/tl_desenvolvedores.dart';
import 'package:tccs/tl_dica.dart';
import 'package:tccs/tl_personagem.dart';
import 'package:tccs/tl_trilha.dart';

class tl_historia extends StatefulWidget {
  tl_historia({super.key});

  @override
  State<tl_historia> createState() => _historia();
}

class _historia extends State<tl_historia> {
  int index = 0;
  List<historiaClass> tlhistoria = [
    const historiaClass(
        'Sua aventura começa em uma rodovia desolada e envolta em névoa. O asfalto, coberto de rachaduras e marcas misteriosas, emana uma sensação de perigo iminente. Leap, guiado por estranhas pistas deixadas pelos alienígenas, segue pela estrada, sentindo a presença invisível de algo ou alguém observando. As sombras, que parecem se mover à margem da estrada, sugerem que Leap está longe de estar sozinho.'),
    const historiaClass(
      'Encontre obstáculos, como veículos abandonados e escombros, que bloqueiam seu caminho, forçando-o a desvendar a melhor rota para avançar. O vento frio e o silêncio perturbador aumentam a tensão. No final da estrada, Leap chega a um porto abandonado, onde as pistas, antes tão claras, subitamente desaparecem. O que parecia ser um caminho definido se transforma em um mistério profundo. Mas Leap sabe que o próximo passo o levará ainda mais fundo em sua jornada.',
    ),
    const historiaClass(
      'Leap avista o mar turbulento à frente, onde símbolos alienígenas estão em cima lago. Para chegar até eles, Leap precisa realizar manobras perigosas de parkour, pulando entre rochas escorregadias e atravessando plataformas que se desintegram ao toque. Cada movimento é calculado, pois um erro pode resultar em uma queda fatal nas águas agitadas',
    ),
    const historiaClass(
      'Superando o desafio de parkour, Leap mergulha no oceano. Enquanto nada pelas profundezas escuras e turbulentas, ele percebe destroços de antigos navios e escombros tecnológicos de origem alienígena. O brilho dos símbolos o guia até uma caverna submersa, onde uma escada antiga emerge das águas. O ar parece diferente aqui, carregado de uma energia estranha e pul-sante. Ele sobe a escada, sentindo que está prestes a desvendar um segredo há muito tempo oculto.',
    ),
    const historiaClass(
      'Leap deve usar seu instinto e habilidades de sobrevivência para decifrar os símbolos esculpidos nas árvores e nas pedras, que indicam o caminho correto. O labirinto testa sua resistência e sagacidade a cada passo. No fim da trilha sinuosa, Leap encontra uma cidadela alienígena secreta, erguida no coração da selva, onde a relíquia que ele procura é venerada como um objeto sagrado.',
    ),
    const historiaClass(
        'A cidadela é um complexo imponente, cercado por alienígenas hostis e um sistema de segurança avançado, com câmeras e guardas patrulhando cons-tantemente. Leap, percebendo que um confronto direto seria suicídio, decide usar suas habilidades furtivas. Ele se esgueira pelas sombras, evitando ser visto e encontrando rotas alternativas para evitar os guardas.'),
    const historiaClass(
        'No centro da cidadela, uma pirâmide alienígena se ergue majestosa, protegida por mais armadilhas mortais e patrulhas. Leap escala a pirâmide, onde cada passo é uma batalha contra o tempo e a vigilância. No topo, ele finalmente en-contra a relíquia alienígena. Mas ao segurá-la, um portal misterioso se abre, sugando-o para um novo mundo: a Fronteira Final.'),
    const historiaClass(
        'Leap desperta na Fronteira Final, uma estrutura colossal em órbita ao redor da Terra, aparentemente construída por uma civilização desconhecida. Ele perce-be que os alienígenas estão em seu encalço, determinados a recuperar a relí-quia a qualquer custo. Correndo pelos corredores estreitos da estação orbital, Leap precisa desviar de obstáculos e escapar dos projéteis disparados contra ele.'),
    const historiaClass(
        'Conforme os inimigos se aproximam, Leap se vê encurralado. A única saída é um buraco negro que pulsa à frente, uma anomalia espacial que parece pro-meter destruição e salvação ao mesmo tempo. Sem opções, Leap toma a deci-são mais ousada de sua vida: ele salta no buraco negro, acreditando que, mesmo que isso signifique sua morte, a relíquia estará fora do alcance dos alienígenas.')
  ];

  void avancarhistoria() {
    setState(() {
      index = (index + 1) % tlhistoria.length;
    });
  }

  void voltarcenario() {
    setState(() {
      index = (index - 1 + tlhistoria.length) % tlhistoria.length;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color.fromARGB(255, 42, 52, 94),
      appBar: AppBar(
        leading: imagem(name: 'assets/icon/1.png'),
        title: const Text('LEAP QUEST',
            style: TextStyle(
              fontSize: 40,
              color: Colors.white,
              fontFamily: 'MotterCorpusStd-Regular',
              fontWeight: FontWeight.w700,
            )),
        backgroundColor: Colors.transparent,
        centerTitle: true,
      ),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('HISTORIA',
              style: TextStyle(
                fontSize: 30,
                color: Colors.white,
                fontFamily: 'MotterCorpusStd-Regular',
                fontWeight: FontWeight.w700,
              )),
          CarouselSlider.builder(
            itemCount: tlhistoria.length,
            itemBuilder: (BuildContext context, int index, int realIndex) {
              return Container(
                margin: const EdgeInsets.all(20),
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [Color(0xff62073e), Color(0xff2667a4)],
                    stops: [0.25, 0.75],
                    begin: Alignment.bottomCenter,
                    end: Alignment.topCenter,
                  ),
                  borderRadius: BorderRadius.circular(15),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.2),
                      spreadRadius: 5,
                      blurRadius: 10,
                      offset: const Offset(0, 3),
                    ),
                  ],
                ),
                child: Column(
                  children: [
                    Text(
                      tlhistoria[index].descricao,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontSize: 15,
                          color: Colors.white),
                      textAlign: TextAlign.justify,
                    ),
                  ],
                ),
              );
            },
            options: CarouselOptions(
              height: 450,
              enlargeCenterPage: true,
              autoPlay: false,
              aspectRatio: 16 / 9,
              enableInfiniteScroll: true,
              viewportFraction: 0.8,
              onPageChanged: (index, reason) {
                setState(() {
                  this.index = index;
                });
              },
            ),
          ),
          const SizedBox(height: 15),
          Container(
            margin: const EdgeInsets.symmetric(horizontal: 20),
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              gradient: const LinearGradient(
                colors: [Color(0xff62073e), Color(0xff2667a4)],
                stops: [0.25, 0.75],
                begin: Alignment.bottomCenter,
                end: Alignment.topCenter,
              ),
              borderRadius: BorderRadius.circular(10),
              boxShadow: [
                BoxShadow(
                  color: Colors.black.withOpacity(0.2),
                  spreadRadius: 3,
                  blurRadius: 5,
                  offset: const Offset(0, 2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_personagem()));
                    }
                  },
                  child: Image.asset('assets/icon/Controle(jogo).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => tl_dica(),
                        ));
                  },
                  child: Image.asset('assets/icon/Lampada(dica).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(builder: (context) => tl_historia()));
                  },
                  child: Image.asset('assets/icon/Livro(historia).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_cenario()));
                    }
                  },
                  child: Image.asset('assets/icon/Mapa(fases).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(context,
                          MaterialPageRoute(builder: (context) => tl_trilha()));
                    }
                  },
                  child: Image.asset('assets/icon/Musica(trilha).png',
                      width: 50, height: 50),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget imagem({required String name}) {
    return GestureDetector(
        onTap: () {
          Navigator.push(context,
              MaterialPageRoute(builder: (context) => tl_desenvolvedores()));
        },
        child: Image.asset(
          name,
          height: 400,
          width: 400,
        ));
  }
}
```

- **O código apresentado define a estrutura de uma tela para exibir a história do jogo Leap Quest.**

# Tela dos Desenvolvedores

``` Dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:tccs/classes.dart';
import 'package:tccs/tl_cenario.dart';
import 'package:tccs/tl_dica.dart';
import 'package:tccs/tl_historia.dart';
import 'package:tccs/tl_personagem.dart';
import 'package:tccs/tl_trilha.dart';

class tl_desenvolvedores extends StatefulWidget {
  tl_desenvolvedores({super.key});

  @override
  State<tl_desenvolvedores> createState() => _ds();
}

class _ds extends State<tl_desenvolvedores> {
  int index = 0;
  List<ds> tlds = [
    const ds('Lucas Carvalho Meira', 'assets/img/Lucas.png', 'Level Design'),
    const ds(
        'Amanda Meneghin Pavarini', 'assets/img/Amanda.png', 'Game Design'),
    const ds('Cauã Magalhães Leão', 'assets/img/Magalhaes.png', 'Level Design'),
    const ds('Vincenzo Monaco', 'assets/img/Vincenzo.png',
        'Programador e Game Tester'),
    const ds(
        'Matheus Seabra Mazucato', 'assets/img/Matheus.png', 'Programador'),
  ];

  void avancards() {
    setState(() {
      index = (index + 1) % tlds.length;
    });
  }

  void voltards() {
    setState(() {
      index = (index - 1 + tlds.length) % tlds.length;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color.fromARGB(255, 42, 52, 94),
      appBar: AppBar(
        leading: imagem(name: 'assets/icon/1.png'),
        title: const Text('LEAP QUEST',
            style: TextStyle(
              fontSize: 40,
              color: Colors.white,
              fontFamily: 'MotterCorpusStd-Regular',
              fontWeight: FontWeight.w700,
            )),
        backgroundColor: Colors.transparent,
        centerTitle: true,
      ),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('DESENVOLVEDORES',
              style: TextStyle(
                fontSize: 30,
                color: Colors.white,
                fontFamily: 'MotterCorpusStd-Regular',
                fontWeight: FontWeight.w700,
              )),
          CarouselSlider.builder(
            itemCount: tlds.length,
            itemBuilder: (BuildContext context, int index, int realIndex) {
              return Container(
                margin: const EdgeInsets.all(20),
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [Color(0xff62073e), Color(0xff2667a4)],
                    stops: [0.25, 0.75],
                    begin: Alignment.bottomCenter,
                    end: Alignment.topCenter,
                  ),
                  borderRadius: BorderRadius.circular(15),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.2),
                      spreadRadius: 5,
                      blurRadius: 10,
                      offset: const Offset(0, 3),
                    ),
                  ],
                ),
                child: Column(
                  children: [
                    Image.asset(
                      tlds[index].img,
                      height: 250,
                      width: 250,
                      fit: BoxFit.contain,
                    ),
                    const SizedBox(height: 10),
                    Text(
                      tlds[index].nome,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontWeight: FontWeight.w700,
                          fontSize: 16,
                          color: Colors.white),
                      textAlign: TextAlign.justify,
                    ),
                    Text(
                      tlds[index].cargo,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontWeight: FontWeight.w700,
                          fontSize: 15,
                          color: Color(0xff9bb2fe)),
                      textAlign: TextAlign.justify,
                    ),
                  ],
                ),
              );
            },
            options: CarouselOptions(
              height: 450,
              enlargeCenterPage: true,
              autoPlay: false,
              aspectRatio: 16 / 9,
              enableInfiniteScroll: true,
              viewportFraction: 0.8,
              onPageChanged: (index, reason) {
                setState(() {
                  this.index = index;
                });
              },
            ),
          ),
          const SizedBox(height: 15),
          Container(
            margin: const EdgeInsets.symmetric(horizontal: 20),
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              gradient: const LinearGradient(
                colors: [Color(0xff62073e), Color(0xff2667a4)],
                stops: [0.25, 0.75],
                begin: Alignment.bottomCenter,
                end: Alignment.topCenter,
              ),
              borderRadius: BorderRadius.circular(10),
              boxShadow: [
                BoxShadow(
                  color: Colors.black.withOpacity(0.2),
                  spreadRadius: 3,
                  blurRadius: 5,
                  offset: const Offset(0, 2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_personagem()));
                    }
                  },
                  child: Image.asset('assets/icon/Controle(jogo).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => tl_dica(),
                        ));
                  },
                  child: Image.asset('assets/icon/Lampada(dica).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(builder: (context) => tl_historia()));
                  },
                  child: Image.asset('assets/icon/Livro(historia).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_cenario()));
                    }
                  },
                  child: Image.asset('assets/icon/Mapa(fases).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(context,
                          MaterialPageRoute(builder: (context) => tl_trilha()));
                    }
                  },
                  child: Image.asset('assets/icon/Musica(trilha).png',
                      width: 50, height: 50),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget imagem({required String name}) {
    return GestureDetector(
        onTap: () {
          Navigator.push(context,
              MaterialPageRoute(builder: (context) => tl_desenvolvedores()));
        },
        child: Image.asset(
          name,
          height: 400,
          width: 400,
        ));
  }
}
```

- **O código para a tela dos desenvolvedores utiliza o Flutter para criar um design interativo e amigável, destacando a equipe por meio de um CarouselSlider**

# Personagem

``` Dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:tccs/classes.dart';
import 'package:tccs/tl_cenario.dart';
import 'package:tccs/tl_desenvolvedores.dart';
import 'package:tccs/tl_dica.dart';
import 'package:tccs/tl_historia.dart';
import 'package:tccs/tl_trilha.dart';

class tl_personagem extends StatefulWidget {
  tl_personagem({super.key});

  @override
  State<tl_personagem> createState() => _personagem();
}

class _personagem extends State<tl_personagem> {
  int index = 0;
  List<personagemClass> personagens = [
    const personagemClass(
      'assets/img/leap.png',
      'Leap',
      'O protagonista da história, um explorador corajoso que busca a relíquia alienígena.',
    ),
    const personagemClass(
      'assets/img/zib.png',
      'ZibZib',
      'Um oponente determinado a impedir Leap de alcançar seu objetivo de conquistar a relíquia.',
    ),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color.fromARGB(255, 42, 52, 94),
      appBar: AppBar(
        leading: imagem(name: 'assets/icon/1.png'),
        title: const Text('LEAP QUEST',
            style: TextStyle(
              fontSize: 40,
              color: Colors.white,
              fontFamily: 'MotterCorpusStd-Regular',
              fontWeight: FontWeight.w700,
            )),
        backgroundColor: Colors.transparent,
        centerTitle: true,
      ),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('PERSONAGENS',
              style: TextStyle(
                fontSize: 30,
                color: Colors.white,
                fontFamily: 'MotterCorpusStd-Regular',
                fontWeight: FontWeight.w700,
              )),
          CarouselSlider.builder(
            itemCount: personagens.length,
            itemBuilder: (BuildContext context, int index, int realIndex) {
              return Container(
                margin: const EdgeInsets.all(20),
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [Color(0xff62073e), Color(0xff2667a4)],
                    stops: [0.25, 0.75],
                    begin: Alignment.bottomCenter,
                    end: Alignment.topCenter,
                  ),
                  borderRadius: BorderRadius.circular(15),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.2),
                      spreadRadius: 5,
                      blurRadius: 10,
                      offset: const Offset(0, 3),
                    ),
                  ],
                ),
                child: Column(
                  children: [
                    Image.asset(
                      personagens[index].img,
                      height: 250,
                      width: 250,
                      fit: BoxFit.contain,
                    ),
                    const SizedBox(height: 10),
                    Text(
                      personagens[index].nome,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontWeight: FontWeight.w700,
                          fontSize: 18,
                          color: Colors.white),
                      textAlign: TextAlign.center,
                    ),
                    Text(
                      personagens[index].descricao,
                      style: const TextStyle(
                          fontFamily: "Comic Sans",
                          fontSize: 15,
                          color: Colors.white),
                      textAlign: TextAlign.justify,
                    ),
                  ],
                ),
              );
            },
            options: CarouselOptions(
              height: 450,
              enlargeCenterPage: true,
              autoPlay: false,
              aspectRatio: 16 / 9,
              enableInfiniteScroll: true,
              viewportFraction: 0.8,
              onPageChanged: (index, reason) {
                setState(() {
                  this.index = index;
                });
              },
            ),
          ),
          const SizedBox(height: 15),
          Container(
            margin: const EdgeInsets.symmetric(horizontal: 20),
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              gradient: const LinearGradient(
                colors: [Color(0xff62073e), Color(0xff2667a4)],
                stops: [0.25, 0.75],
                begin: Alignment.bottomCenter,
                end: Alignment.topCenter,
              ),
              borderRadius: BorderRadius.circular(10),
              boxShadow: [
                BoxShadow(
                  color: Colors.black.withOpacity(0.2),
                  spreadRadius: 3,
                  blurRadius: 5,
                  offset: const Offset(0, 2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_personagem()));
                    }
                  },
                  child: Image.asset('assets/icon/Controle(jogo).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => tl_dica(),
                        ));
                  },
                  child: Image.asset('assets/icon/Lampada(dica).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(builder: (context) => tl_historia()));
                  },
                  child: Image.asset('assets/icon/Livro(historia).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_cenario()));
                    }
                  },
                  child: Image.asset('assets/icon/Mapa(fases).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(context,
                          MaterialPageRoute(builder: (context) => tl_trilha()));
                    }
                  },
                  child: Image.asset('assets/icon/Musica(trilha).png',
                      width: 50, height: 50),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget imagem({required String name}) {
    return GestureDetector(
        onTap: () {
          Navigator.push(context,
              MaterialPageRoute(builder: (context) => tl_desenvolvedores()));
        },
        child: Image.asset(
          name,
          height: 400,
          width: 400,
        ));
  }
}
```

- **A tela de Personagens apresenta um design funcional e dinâmico, com um foco claro na exibição dos personagens principais do jogo.**

# Tela das Trilhas

``` Dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:audioplayers/audioplayers.dart';
import 'package:tccs/classes.dart';
import 'package:tccs/tl_cenario.dart';
import 'package:tccs/tl_dica.dart';
import 'package:tccs/tl_personagem.dart';
import 'package:tccs/tl_historia.dart';

class tl_trilha extends StatefulWidget {
  tl_trilha({super.key});

  @override
  State<tl_trilha> createState() => _TrilhaState();
}

class _TrilhaState extends State<tl_trilha> {
  int index = 0;
  final AudioPlayer _audioPlayer = AudioPlayer();

  List<TrilhaClass> trilhas = [
    TrilhaClass(
      'assets/img/rio.png', // Caminho da imagem correto
      'Fase 2', // Descrição
      'https://www.dropbox.com/scl/fi/hr6dfd60h41k209h0rsmk/Fase2.ogg?rlkey=bju6gw27aoulw807pj174ifw9&st=o1ohlzei&raw=1',
    ),
    TrilhaClass(
      'assets/img/labirinto.png',
      'Fase 3',
      'https://www.dropbox.com/scl/fi/y9ice63rt16kho8l2zve5/Fase3.mp3?rlkey=9yziz44lnnfrfujeeeeoxvzlx&st=zpt0egvj&raw=1',
    ),
    TrilhaClass(
      'assets/img/cidadela.png',
      'Fase 4',
      'https://www.dropbox.com/scl/fi/acx3o93n5ynkgq9utjw0m/Fase4.mp3?rlkey=6auyymiuwpoi8gpl297m13aor&st=j704tzm0&raw=1',
    ),
    TrilhaClass(
      'assets/img/fronteira_final.png',
      'Fase 5',
      'https://www.dropbox.com/scl/fi/5zmxvuzvd86ck3elnqpan/Fase5.mp3?rlkey=rzimm9bnyc9l2uqddepbhgkzh&st=664f1iui&raw=1',
    ),
  ];

  void tocarAudio(String url) async {
    await _audioPlayer
        .stop(); // Para o áudio anterior antes de tocar o próximo.
    await _audioPlayer.play(url);
  }

  void avancarTrilha() {
    setState(() {
      index = (index + 1) % trilhas.length;
      tocarAudio(trilhas[index].audioUrl);
    });
  }

  void voltarTrilha() {
    setState(() {
      index = (index - 1 + trilhas.length) % trilhas.length;
      tocarAudio(trilhas[index].audioUrl);
    });
  }

  @override
  void dispose() {
    _audioPlayer.dispose(); // Libera recursos ao sair.
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color.fromARGB(255, 42, 52, 94),
      appBar: AppBar(
        leading: imagem(name: 'assets/icon/1.png'),
        title: const Text('LEAP QUEST',
            style: TextStyle(
              fontSize: 40,
              color: Colors.white,
              fontFamily: 'MotterCorpusStd-Regular',
              fontWeight: FontWeight.w700,
            )),
        backgroundColor: Colors.transparent,
        centerTitle: true,
      ),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          const Text('TRILHAS',
              style: TextStyle(
                fontSize: 30,
                color: Colors.white,
                fontFamily: 'MotterCorpusStd-Regular',
                fontWeight: FontWeight.w700,
              )),
          CarouselSlider.builder(
            itemCount: trilhas.length,
            itemBuilder: (BuildContext context, int index, int realIndex) {
              return Container(
                margin: const EdgeInsets.all(20),
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [Color(0xff62073e), Color(0xff2667a4)],
                    stops: [0.25, 0.75],
                    begin: Alignment.bottomCenter,
                    end: Alignment.topCenter,
                  ),
                  borderRadius: BorderRadius.circular(15),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.2),
                      spreadRadius: 5,
                      blurRadius: 10,
                      offset: const Offset(0, 3),
                    ),
                  ],
                ),
                child: Column(
                  children: [
                    Image.asset(
                      trilhas[index].img,
                      height: 200,
                      width: 200,
                      fit: BoxFit.cover,
                    ),
                    const SizedBox(height: 10),
                    const SizedBox(height: 10),
                    ElevatedButton(
                      onPressed: () {
                        tocarAudio(trilhas[index].audioUrl);
                      },
                      child: const Text('Tocar Música'),
                    ),
                  ],
                ),
              );
            },
            options: CarouselOptions(
              height: 450,
              enlargeCenterPage: true,
              autoPlay: false,
              aspectRatio: 16 / 9,
              enableInfiniteScroll: true,
              viewportFraction: 0.8,
              onPageChanged: (index, reason) {
                setState(() {
                  this.index = index;
                });
                tocarAudio(trilhas[index].audioUrl);
              },
            ),
          ),
          const SizedBox(height: 15),
          Container(
            margin: const EdgeInsets.symmetric(horizontal: 20),
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              gradient: const LinearGradient(
                colors: [Color(0xff62073e), Color(0xff2667a4)],
                stops: [0.25, 0.75],
                begin: Alignment.bottomCenter,
                end: Alignment.topCenter,
              ),
              borderRadius: BorderRadius.circular(10),
              boxShadow: [
                BoxShadow(
                  color: Colors.black.withOpacity(0.2),
                  spreadRadius: 3,
                  blurRadius: 5,
                  offset: const Offset(0, 2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_personagem()));
                    }
                  },
                  child: Image.asset('assets/icon/Controle(jogo).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => tl_dica(),
                        ));
                  },
                  child: Image.asset('assets/icon/Lampada(dica).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(builder: (context) => tl_historia()));
                  },
                  child: Image.asset('assets/icon/Livro(historia).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (context) => tl_cenario()));
                    }
                  },
                  child: Image.asset('assets/icon/Mapa(fases).png',
                      width: 50, height: 50),
                ),
                GestureDetector(
                  onTap: () {
                    {
                      Navigator.push(context,
                          MaterialPageRoute(builder: (context) => tl_trilha()));
                    }
                  },
                  child: Image.asset('assets/icon/Musica(trilha).png',
                      width: 50, height: 50),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget imagem({required String name}) {
    return GestureDetector(
        onTap: () {
          Navigator.push(
              context, MaterialPageRoute(builder: (context) => tl_dica()));
        },
        child: Image.asset(
          name,
          height: 400,
          width: 400,
        ));
  }
}
```

- **Essa tela, chamada tl_trilha, foi projetada para permitir que os usuários explorem e ouçam as trilhas sonoras associadas às fases do jogo.**