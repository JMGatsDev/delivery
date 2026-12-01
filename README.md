# 🛵 Delivery (Android nativo)

App de delivery para Android, feito em **Java** com **Firebase**. 🚧 **Em desenvolvimento**: por enquanto estão prontas as telas de **login** e **cadastro de usuário**.

<!-- Prints: adicionar imagens em docs/prints/ e descomentar
<p align="center">
  <img src="docs/prints/login.png" width="230">
  <img src="docs/prints/cadastro.png" width="230">
</p>
-->

## ✨ Funcionalidades
- [x] Tela de login
- [x] Tela de cadastro de usuário
- [ ] Cardápio e carrinho
- [ ] Pedidos

## 🛠️ Tecnologias
- **Java**, Android SDK 35 (mínimo: Android 7.0 / API 24)
- **Firebase:** Authentication, Cloud Firestore e Storage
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
