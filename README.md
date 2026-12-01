# 🛵 Delivery (Android nativo)

App de delivery para Android, feito em **Java** com **Firebase**. 🚧 **Em desenvolvimento**: por enquanto funciona o **cadastro de usuário** (Firebase Auth); a tela de **login** existe só no layout.

<!-- Prints: adicionar imagens em docs/prints/ e descomentar
<p align="center">
  <img src="docs/prints/login.png" width="230">
  <img src="docs/prints/cadastro.png" width="230">
</p>
-->

## ✨ Funcionalidades
- [x] Cadastro de usuário com e-mail e senha (Firebase Auth)
- [ ] Salvar nome e foto do usuário (Firestore e Storage já estão nas dependências)
- [ ] Login (o layout existe; falta ligar o botão Entrar ao Firebase Auth)
- [ ] Cardápio e carrinho
- [ ] Pedidos

## 🛠️ Tecnologias
- **Java**, Android SDK 35 (mínimo: Android 7.0 / API 24)
- **Firebase:** Authentication (em uso); Cloud Firestore e Storage (nas dependências, ainda não usados)
- **Material Components**, ConstraintLayout e CircleImageView
- Gradle com Kotlin DSL e version catalog

## 🧱 Estrutura
```
app/src/main/
├── java/com/example/delivery/   # MainActivity, Form_Login, Form_Cadastro
└── res/layout/                  # telas em XML
```

## ▶️ Como rodar
1. Abra o projeto no **Android Studio**.
2. Crie um projeto no Firebase, adicione um app Android com o pacote `com.example.delivery`
   e coloque o `google-services.json` dentro da pasta `app/`.
3. Ative **Email/Senha** no Firebase Authentication.
4. Rode no emulador ou no celular.

---
Desenvolvido por **João Marcos Gatis**. [Portfólio](https://jmgatsdev.github.io) · [LinkedIn](https://www.linkedin.com/in/joaomarcosgatis/)
