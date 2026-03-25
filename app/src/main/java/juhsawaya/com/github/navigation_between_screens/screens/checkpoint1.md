# Checkpoint — Navigation Compose: Passagem de Parâmetros entre Telas

Este checkpoint documenta a evolução do projeto de navegação entre telas no Android com Jetpack Compose. O objetivo foi adicionar passagem de parâmetros entre as telas, partindo do projeto base que já tinha a estrutura de navegação funcionando.

---

## Contexto do projeto antes das mudanças

O projeto já tinha quatro telas: `LoginScreen`, `MenuScreen`, `PerfilScreen` e `PedidosScreen`. A navegação entre elas funcionava, mas nenhuma tela recebia dados de outra — era tudo navegação simples sem troca de informação. O que precisava ser feito era justamente implementar essa troca de dados entre as telas.

A estrutura de navegação fica toda centralizada na `MainActivity`, dentro do `NavHost`. É lá onde são declaradas as rotas e os parâmetros que cada tela aceita. As próprias telas não precisam saber nada disso — elas apenas recebem os dados prontos como parâmetros do composable.

---

## Commit 1 — Parâmetros obrigatórios na tela de Perfil

A primeira coisa implementada foi fazer a `PerfilScreen` receber `nome` e `idade` de quem navegar até ela. Esses dois parâmetros são **obrigatórios** — não faz sentido abrir a tela de perfil sem saber de quem é o perfil.

Para parâmetros obrigatórios, a sintaxe usada na rota é colocar o nome do parâmetro entre chaves diretamente no caminho:

```kotlin
composable(
    route = "perfil/{nome}/{idade}",
    arguments = listOf(
        navArgument("nome") { type = NavType.StringType },
        navArgument("idade") { type = NavType.IntType }
    )
) {
    val nome: String? = it.arguments?.getString("nome", "Usuário Genérico")
    val idade: Int? = it.arguments?.getInt("idade", 0)
    PerfilScreen(
        modifier = Modifier.padding(innerPadding),
        navController,
        nome!!,
        idade!!
    )
}
```

O `{nome}` e `{idade}` na rota dizem pro Navigation Compose que esses valores vão vir embutidos no próprio caminho da URL de navegação. Quando alguém chama `navController.navigate("perfil/Fulano de Tal/27")`, o framework pega `"Fulano de Tal"` e associa ao `nome`, e `"27"` ao `idade` — tudo automaticamente, pela posição na rota.

O `navArgument` serve pra declarar o tipo de cada parâmetro. Isso importa porque toda URL é basicamente uma string, então o Navigation precisa saber como converter o valor. O `NavType.IntType` faz o trabalho de pegar a string `"27"` e transformar no inteiro `27` antes de entregar pro composable. Se eu tivesse deixado como `StringType` e tentado usar como inteiro, teria que fazer o `toInt()` na mão e ainda correr o risco de erro se o valor não fosse numérico.

Depois de declarar os argumentos, os valores são extraídos do bundle com `it.arguments?.getString("nome")` e `it.arguments?.getInt("idade")`. O `it` aqui é o `NavBackStackEntry`, que carrega todas as informações da rota atual incluindo os argumentos. O `?.` existe porque `arguments` tecnicamente pode ser nulo, mas na prática com parâmetros obrigatórios declarados isso não acontece.

O `!!` no final é justamente por isso — como os parâmetros são obrigatórios na rota, o Navigation não deixa nem chegar nesse ponto sem eles. Então o `!!` é seguro aqui.

A `PerfilScreen` em si ficou simples:

```kotlin
@Composable
fun PerfilScreen(
    modifier: Modifier = Modifier,
    navController: NavController,
    nome: String,
    idade: Int
) {
    Box(
        modifier = modifier
            .fillMaxSize()
            .background(Color(0xFF329F6B))
            .padding(32.dp)
    ) {
        Text(
            text = "PERFIL - $nome tem $idade anos",
            fontSize = 24.sp,
            fontWeight = FontWeight.Bold,
            color = Color.White
        )
        Button(
            onClick = { navController.navigate("menu") },
            colors = ButtonDefaults.buttonColors(Color.White),
            modifier = Modifier.align(Alignment.Center)
        ) {
            Text(text = "Voltar", fontSize = 20.sp, color = Color.Blue)
        }
    }
}
```

Ela recebe `nome: String` e `idade: Int` já convertidos e prontos pra usar. A tela não sabe nada sobre Navigation, não acessa bundle, não faz parse de nada — só exibe o que recebe. Isso é proposital: a responsabilidade de extrair e converter os argumentos fica na `MainActivity`, e a tela fica focada só em mostrar os dados.

O texto `"PERFIL - $nome tem $idade anos"` usa a interpolação de string do Kotlin, que simplesmente substitui o `$nome` e `$idade` pelos valores em tempo de execução.

---

## Commit 2 — Parâmetros opcionais na tela de Pedidos

A `PedidosScreen` foi feita diferente: ela aceita um parâmetro `cliente`, mas esse parâmetro é **opcional**. A tela precisa funcionar mesmo se ninguém passar o nome do cliente.

Pra isso, em vez de colocar o parâmetro no caminho da rota, ele vai como query string:

```kotlin
composable(
    route = "pedidos?cliente={cliente}",
    arguments = listOf(navArgument("cliente") {
        defaultValue = "Cliente Genérico"
    })
) {
    PedidosScreen(
        modifier = Modifier.padding(innerPadding),
        navController,
        it.arguments?.getString("cliente")
    )
}
```

A diferença entre `perfil/{nome}` e `pedidos?cliente={cliente}` é exatamente essa: o primeiro exige que o valor esteja lá, o segundo permite que ele não esteja. Se alguém navegar pra `"pedidos"` sem nenhuma query string, o Navigation automaticamente injeta o `defaultValue` `"Cliente Genérico"` no lugar. Isso garante que a tela nunca vai receber um nulo inesperado por causa de um parâmetro faltando.

Repara que aqui não foi necessário declarar o `NavType`. Quando não se declara, o Navigation assume `StringType` por padrão. Como o cliente é uma string, isso funciona direto.

A `PedidosScreen`:

```kotlin
@Composable
fun PedidosScreen(
    modifier: Modifier = Modifier,
    navController: NavController,
    cliente: String?
) {
    Box(
        modifier = modifier
            .fillMaxSize()
            .background(Color(0xFFFA9A9A9))
            .padding(32.dp)
    ) {
        Text(
            text = "PEDIDOS - $cliente",
            fontSize = 24.sp,
            fontWeight = FontWeight.Bold,
            color = Color.White
        )
        Button(
            onClick = { navController.navigate("menu") },
            colors = ButtonDefaults.buttonColors(Color.White),
            modifier = Modifier.align(Alignment.Center)
        ) {
            Text(text = "Voltar", fontSize = 20.sp, color = Color.Blue)
        }
    }
}
```

O tipo `String?` (nullable) vem do fato de que `getString()` retorna `String?`. Na prática, com o `defaultValue` definido, o valor nunca vai ser nulo em execução — mas o contrato do tipo é mantido do mesmo jeito. Uma melhoria seria usar `"PEDIDOS - ${cliente ?: "Sem cliente"}"` pra tratar o nulo explicitamente, mas para fins do projeto está funcionando.

---

## Commit 3 — Navegando com o parâmetro opcional preenchido

Aqui o foco foi mostrar a diferença entre navegar com e sem o parâmetro. No `MenuScreen`, o botão de Pedidos foi configurado assim:

```kotlin
Button(
    onClick = { navController.navigate("pedidos?cliente=Cliente XPTO") },
    colors = ButtonDefaults.buttonColors(Color.White),
    modifier = Modifier.size(width = 200.dp, height = 48.dp)
) {
    Text(text = "Pedidos", fontSize = 20.sp, color = Color.Blue)
}
```

A string `"pedidos?cliente=Cliente XPTO"` passa o valor `"Cliente XPTO"` pra tela de Pedidos. O Navigation faz o parse da query string e injeta esse valor no bundle, substituindo o `defaultValue`.

O ponto importante desse commit é entender quando o `defaultValue` entra em jogo e quando não entra:

- `navController.navigate("pedidos")` → cliente recebe `"Cliente Genérico"` (o defaultValue)
- `navController.navigate("pedidos?cliente=Cliente XPTO")` → cliente recebe `"Cliente XPTO"`
- `navController.navigate("pedidos?cliente=")` → cliente recebe `""` (string vazia, que não é nulo)

Ou seja, o `defaultValue` só é usado quando o parâmetro está completamente ausente da URL. Se você passar a chave com valor vazio, ele respeita o valor vazio.

Isso mostra que parâmetros opcionais com query string são bem flexíveis — dá pra usar pra filtros, pré-preenchimento de telas, ou qualquer situação onde o dado é contextual e não sempre necessário.

---

## Commit 4 — Múltiplos parâmetros juntos na mesma rota

Esse commit consolida a passagem de múltiplos parâmetros de tipos diferentes na rota do Perfil. O grafo de navegação completo ficou assim:

```kotlin
NavHost(
    navController = navController,
    startDestination = "login",
) {
    composable(route = "login") {
        LoginScreen(modifier = Modifier.padding(innerPadding), navController)
    }
    composable(route = "menu") {
        MenuScreen(modifier = Modifier.padding(innerPadding), navController)
    }
    composable(
        route = "pedidos?cliente={cliente}",
        arguments = listOf(navArgument("cliente") {
            defaultValue = "Cliente Genérico"
        })
    ) {
        PedidosScreen(
            modifier = Modifier.padding(innerPadding),
            navController,
            it.arguments?.getString("cliente")
        )
    }
    composable(
        route = "perfil/{nome}/{idade}",
        arguments = listOf(
            navArgument("nome") { type = NavType.StringType },
            navArgument("idade") { type = NavType.IntType }
        )
    ) {
        val nome: String? = it.arguments?.getString("nome", "Usuário Genérico")
        val idade: Int? = it.arguments?.getInt("idade", 0)
        PerfilScreen(
            modifier = Modifier.padding(innerPadding),
            navController,
            nome!!,
            idade!!
        )
    }
}
```

O que torna interessante a rota `"perfil/{nome}/{idade}"` é que ela combina dois parâmetros de tipos diferentes num único caminho. O Navigation resolve isso pela posição: o primeiro segmento dinâmico depois de `"perfil/"` vai pro `nome`, o segundo vai pro `idade`. A ordem dos `navArgument` na lista não define a ordem de extração — quem define isso é a posição na string da rota.

Pra entender melhor o que acontece quando o botão de Perfil é clicado no Menu:

```kotlin
// MenuScreen dispara:
navController.navigate("perfil/Fulano de Tal/27")

// O Navigation decompõe a URL:
//   nome  → "Fulano de Tal"  (String, sem conversão)
//   idade → 27               (Int, convertido de "27")

// Na MainActivity, o bundle é lido:
val nome: String? = it.arguments?.getString("nome", "Usuário Genérico")  // → "Fulano de Tal"
val idade: Int? = it.arguments?.getInt("idade", 0)                        // → 27

// PerfilScreen recebe:
//   nome  = "Fulano de Tal"
//   idade = 27
// E exibe: "PERFIL - Fulano de Tal tem 27 anos"
```

Uma coisa que vale destacar é o motivo de extrair os valores na `MainActivity` em vez de dentro da `PerfilScreen`. Se a tela fosse responsável por ler o `NavBackStackEntry` sozinha, ela estaria acoplada à API de Navigation — não conseguiria ser testada isoladamente sem simular toda a estrutura de navegação. Da forma como está, dá pra chamar `PerfilScreen("Fulano", 27)` em qualquer preview ou teste sem depender de nada do Navigation.

---

## Diferença entre os dois tipos de parâmetro

Resumindo o que foi implementado nos quatro commits:

**Path parameter** (`{param}` no caminho): obrigatório. A rota não existe sem ele. Usado quando o dado é essencial pra identidade da tela, como o nome e a idade no Perfil.

**Query parameter** (`?param={param}`): opcional. A rota funciona sem ele, e o `defaultValue` garante um fallback. Usado quando o dado é complementar, como o nome do cliente nos Pedidos.

Os dois tipos coexistem no mesmo grafo sem problema, e é possível combinar os dois em uma única rota se necessário — por exemplo `"pedidos/{id}?filtro={filtro}"` teria um id obrigatório e um filtro opcional.
