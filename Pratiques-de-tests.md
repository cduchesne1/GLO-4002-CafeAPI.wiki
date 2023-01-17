Voici les pratiques de test définies et appliquées par l'équipe.

# Pyramide de tests
L'équipe souhaite respecter le concept de pyramide de tests, selon lequel plus on monte dans la pyramide, moins les tests sont nombreux et plus ils couvrent de code (pris individuellement).
```
                /\
               /  \
              /    \
             /  e2e \
            /--------\
           /   integ  \
          /------------\
         /     unit     \
        /________________\
```

# Tests unitaires
L'équipe encourage fortement le TDD (développement piloté par les tests). Ainsi, les tests unitaires devraient être nombreux et couvrir une proportion importante du code. Tout ce qui peut être testé doit l'être.

# Tests d'intégration
Pour l'instant, aucun test d'intégration n'est prévu par l'équipe. Cela sera peut-être appelé à changer au cours du projet.

# Tests end to end
Les tests de bout en bout (end to end) conçus par l'équipe font des appels HTTP au serveur. On teste chaque route (endpoint), mais on ne teste pour chacune que le _happy path_, le cas de réussite. On ne fait ainsi pas de requêtes invalides pour tester les messages d'erreurs retournés.

# Nommage des tests
Afin d'avoir un nommage uniforme partout dans l'application, nous allons utiliser la forme **Given/When/Should**. On utilise le **camel case et les underscore (_)** pour séparer les 3 parties.

### Given
La partie **given** explique ce qui est passé comme input initial de la situation. Par exemple, on pourrait avoir `givenAnEmptyString` ou `givenANumberOutOfRange`, etc. Il est à noter que parfois il n'y a pas d'input passé au test et dans ce cas la partie given est omise dans le nom du test.

### When
La partie **when** explique l'action testée par le test. Par exemple, on pourrait avoir `whenCreatingCube` ou `whenSendingMessage`, etc.

### Should
La partie **should** explique le résutat attendu par le test. Par exemple, on pourrait avoir `shouldHaveAName` ou `shouldThrowInvalidParameterException`, etc.

### Exemple de noms complets de tests:

`givenAnEvenNumber_whenCheckingIfPair_shouldReturnTrue()`

`givenAnEmptyName_whenCreatingUser_shouldThrowInvalidParameterException()`

# Formattage des tests

Pour avoir des tests faciles à lire nous allons séparer les 3 sections (Arrange, Act et Assert) par un espace afin que les différentes sections soient claires. Voici un exemple ci-dessous (dans nos vrais tests ne pas mettre les 3 commentaires):

```Java
  @Test
  public void givenSellerModel_whenToSeller_shouldReturnSeller() {
    // Arrange
    SellerModel sellerModel = new SellerModel();
    sellerModel.name = SELLER_NAME;
    sellerModel.bio = SELLER_BIO;
    sellerModel.birthDate = SELLER_BIRTHDATE.format(DateTimeFormatter.ISO_LOCAL_DATE);
    sellerModel.createdAt = SELLER_DATE.toString();
    sellerModel.id = SELLER_ID;

    // Act
    Seller seller = sellerModelAssembler.toSeller(sellerModel);

    // Assert
    assertEquals(SELLER_NAME, seller.getName());
    assertEquals(SELLER_BIO, seller.getBio());
    assertEquals(SELLER_BIRTHDATE, seller.getBirthDate());
    assertEquals(SELLER_DATE, seller.getCreatedAt());
    assertEquals(SELLER_ID, seller.getId());
  }
```