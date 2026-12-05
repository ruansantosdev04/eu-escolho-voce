<img width="3200" height="1800" alt="capa (8)" src="https://github.com/user-attachments/assets/7e829b9b-b625-4b48-a1b2-9f07efffb075" />
<img width="3200" height="1800" alt="como-funciona" src="https://github.com/user-attachments/assets/3b4cfad3-08d8-42d8-9f83-9566e0645ba2" />
<img width="792" height="1640" alt="2-sem-tema" src="https://github.com/user-attachments/assets/d5824e0c-c50e-41af-8cce-8e5b0339dcf7" />
<img width="792" height="1640" alt="1-inicial" src="https://github.com/user-attachments/assets/7a652ec3-9164-4d1e-8410-a0b0049f105b" />
<img width="792" height="1640" alt="5-filme" src="https://github.com/user-attachments/assets/62c9f6c9-a1c1-4c0e-b406-0d047a68b9fd" />
<img width="792" height="1640" alt="3-janta" src="https://github.com/user-attachments/assets/c99e9768-8687-4d3c-8e56-8a140accb847" />
<img width="792" height="1640" alt="4-festa" src="https://github.com/user-attachments/assets/e3a17f07-cb07-477c-ae19-69dd39f8bd90" />

```markdown
# Eu escolho você! 🎲

Aplicativo Android de sorteio feito em **Kotlin**. Não sabe o que comer, o que fazer na festa ou que filme assistir? Escolha o tema e deixe o app decidir por você.

![Capa](./docs/capa.png)

## 📱 Como usar

1. Toque em um tema: **Janta**, **Festa** ou **Filme**.
2. Toque em **Clique para sortear**.
3. O resultado aparece logo abaixo. Quer outro? É só tocar de novo.

Se você tocar em sortear sem escolher um tema, o app avisa: *"Escolha Janta, Festa ou Filme primeiro!"*

## 🎲 Opções de cada tema

| 🍕 Janta | 🎉 Festa | 🎬 Filme |
|---------|---------|---------|
| Pizza | Música ao vivo | Comédia |
| Lasanha | Karaokê | Terror |
| Churrasco | Jogos | Ação |
| Sushi | Open bar | Romance |
| Hambúrguer | Dança | Ficção científica |

![Como funciona](./docs/como-funciona.png)

## 🛠️ Tecnologias

- Kotlin
- Android SDK (Views + XML)
- AppCompat, ConstraintLayout e Material Components (tema Material 3)
- Gradle (Kotlin DSL) com version catalog

## ▶️ Como rodar

Abra o projeto no Android Studio, aguarde o Gradle sincronizar e execute o app em um emulador ou celular com Android 7.0 (API 24) ou superior.
```

---

**Eu escolho você! — App de sorteio para Android**

Aplicativo Android nativo em Kotlin que sorteia uma sugestão dentro de três temas: janta, festa ou filme. A interface foi montada em XML com ConstraintLayout e botões do Material 3. Cada botão está ligado direto a uma função da Activity pelo atributo `android:onClick`. A Activity guarda o tema escolhido numa variável que aceita nulo, e um `when` decide de qual lista sortear, usando `Random.nextInt()`. Se nenhum tema foi escolhido, o app mostra uma mensagem pedindo a escolha. O projeto usa Gradle com Kotlin DSL e version catalog (`libs.versions.toml`).

**Stack:** Kotlin · Android SDK · XML/ConstraintLayout · Material 3 · Gradle

---

"O que vamos comer hoje?" 🤔 Resolvi essa com código!

Criei o "Eu escolho você!", um app Android que sorteia uma sugestão para você em três temas:

🍕 Janta: pizza, lasanha, churrasco…
🎉 Festa: karaokê, jogos, música ao vivo…
🎬 Filme: comédia, terror, ação…

Escolheu o tema, tocou em sortear, pronto!

O que pratiquei:
✅ Montar telas em XML com ConstraintLayout
✅ Ligar botões a funções em Kotlin
✅ Guardar estado na Activity e decidir com when
✅ Sortear com Random

Código no GitHub: github.com/ruansantosdev04/eu-escolho-voce

#Android #Kotlin #DesenvolvimentoMobile #AndroidStudio #Estudos

---

App Android em Kotlin que sorteia o que comer, o que fazer na festa ou qual filme assistir.

---

Sabe quando ninguém consegue decidir o que vai jantar ou qual filme assistir? Foi daí que veio a ideia desse app. O nome é uma brincadeira com o famoso "eu escolho você!", só que aqui quem escolhe é o celular.

O funcionamento é bem direto: na tela tem três botões de tema (Janta, Festa e Filme) e um botão de sortear. Você toca no tema, depois em "Clique para sortear", e o app mostra o resultado, tipo "Para a janta, sorteamos: Pizza". Cada tema tem cinco opções, e dá para sortear várias vezes seguidas até sair algo que agrade. Se você esquecer de escolher o tema e tocar direto em sortear, o app avisa que precisa escolher primeiro.

Foi um dos meus primeiros apps Android, então o foco foi entender o básico: como a tela em XML conversa com o código em Kotlin e como guardar uma escolha do usuário para usar depois.

### Tecnologias que usei

- **Kotlin:** a linguagem do app. Toda a lógica está na `MainActivity`. As opções de cada tema ficam em listas imutáveis (`listOf`), e o texto do resultado é montado com string templates (`"Para a janta, sorteamos: $item"`).

- **Android SDK e Activity:** a `MainActivity` herda de `AppCompatActivity`. No `onCreate`, carrego a tela com `setContentView` e uso `enableEdgeToEdge()` com `ViewCompat.setOnApplyWindowInsetsListener` para o conteúdo não ficar embaixo da barra de status nem da barra de navegação.

- **Layout em XML com ConstraintLayout:** a tela fica no `activity_main.xml`. Cada elemento é posicionado em relação aos outros (por exemplo, o botão Filme fica abaixo do Festa, e o resultado fica abaixo do botão de sortear), e uso `layout_constraintHorizontal_bias` para ajustar a posição na horizontal.

- **Eventos de clique com android:onClick:** em vez de criar listeners no código, liguei cada botão direto a uma função pelo XML (`android:onClick="Janta"`, `"Festa"`, `"Filme"` e `"Sortear"`). Cada função recebe a `View` que foi tocada.

- **Estado e decisão:** o tema escolhido fica numa variável `String?` (`opcaoSelecionada`), que começa como `null`. Na hora de sortear, um `when` vê qual tema está guardado e sorteia da lista certa. O `else` cobre o caso de nenhum tema ter sido escolhido.

- **Sorteio com Random:** uso `Random.nextInt(lista.size)`, do `kotlin.random`, para pegar uma posição aleatória da lista. O resultado aparece num `TextView`, que encontro com `findViewById`.

- **Material Design 3:** o app usa o tema `Theme.Material3.DayNight.NoActionBar`, que deixa os botões arredondados e funciona tanto no modo claro quanto no escuro.

- **Gradle (Kotlin DSL) e version catalog:** o build é configurado em `build.gradle.kts`, e as versões das bibliotecas (AppCompat, Core KTX, ConstraintLayout, Material) ficam centralizadas no `gradle/libs.versions.toml`. O app funciona a partir do Android 7.0 (API 24).

- **Android Studio:** usei para criar o projeto, desenhar o layout e rodar no emulador.
