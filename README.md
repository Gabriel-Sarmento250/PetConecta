# 🐾 PetConecta

Aplicativo mobile desenvolvido em **React Native + Expo + TypeScript** para divulgação, busca e adoção de pets. O app conecta pessoas que perderam seus animais, encontraram pets na rua ou desejam colocá-los para adoção, permitindo o gerenciamento completo de anúncios com fotos, vídeos, localização e contato.

## ✨ Funcionalidades

- 🔍 **Busca e filtros** — pesquise pets pelo nome e filtre por situação (Todos, Perdido, Encontrado, Adoção)
- 🐶 **Feed de pets** — lista pets vindos de uma API pública combinados com os pets cadastrados pelo próprio usuário
- ❤️ **Favoritos** — favorite e desfavorite pets, com tela dedicada e persistência local
- ➕ **Cadastro de pets** — nome, descrição, contato (e-mail ou telefone com validação), situação, até 5 fotos/vídeos da galeria e captura de localização via GPS
- ✏️ **Edição e gerenciamento** — edite, marque como adotado ou exclua os pets cadastrados por você
- 🎬 **Suporte a imagens e vídeos** — carrossel de mídias na tela de detalhes com player nativo
- 📍 **Localização integrada** — abre a localização do pet diretamente no Google Maps
- 💾 **Persistência local** — favoritos e pets do usuário salvos com `AsyncStorage`

## 🛠️ Tecnologias

- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [React Navigation](https://reactnavigation.org/) (native-stack)
- [expo-image-picker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
- [expo-location](https://docs.expo.dev/versions/latest/sdk/location/)
- [expo-video](https://docs.expo.dev/versions/latest/sdk/video/)
- [@react-native-async-storage/async-storage](https://react-native-async-storage.github.io/async-storage/)
- [EAS Build](https://docs.expo.dev/build/introduction/)

## 📱 Telas

| Tela | Descrição |
|------|-----------|
| **Home** | Feed de pets com busca por nome e filtros por situação |
| **Detalhes** | Carrossel de mídias, informações, contato, mapa e ações do dono |
| **Cadastrar** | Formulário de cadastro de pet com mídias e localização |
| **Editar** | Edição dos dados de um pet cadastrado pelo usuário |
| **Favoritos** | Lista de pets favoritados |

## 📂 Estrutura do projeto
