# Pojmenování namespaců v jednotném vs. množném čísle

Hodně záleží na členění kódu respketive jeho abstrakci, když budu chtít někam zapouzdřit HTTP request a response, tak objekty Request a Response dám do namespacu Http, případně v namespacu Http vytvořím namespace Request a Resposne, kdy v příslušných namespacech bude RequestService a ResponseService.

- **Http**
  - **Request**
    - **RequestEntity**
    - **RequestService**
  - **Response**
    - **ResponseEntity**
    - **ResponseService**

Opačný přístup by mohl být, kdybych v namespacu Http vytvořil namespace Services a do něj umístil RequestService a ResponseService. To je také validní, ale držel bych se spíše předchozího postupu, který se na to dívá více modelově a snaží se to více abstrahovat reálné objekty.

- Http
  - Entities
    - RequestEntity
    - ResponseEntity
  - Services
    - RequestService
    - ResponseService

Poměrně hezky je to popsáno v následujícím komentáři:

> If a package is named in the singular, it doesn't mean that each member of the package is an instance of the package; it contains related but heterogeneous concepts. If it is named in the plural (as they often are), I would expect that the package contains homogeneous concepts.

**Heterogení** - v namespacu Request mám objekty typu service, facade, mapper…

**Homogení** - mám namespace Service a v něm RequestService, ResponseService - tedy objekty podobných vlastností - funkcionality

# Název třídy s předmětnou doménou vs obecný název (doména v NS)

Často jsme ještě naráželi na téma jestli bychom v namespacu Control měli mít objekt pojmenovaný jenom Control nebo třeba ProductBoxControl, narazil jsem na zajímavou poznámku, která se mi celkem líbí, neříká, že v názvu objektu má být zopakovaný celý namespace, ale že název objektu by měl i bez namespacu říct o co se jedná, lépe je to vidět v ukázce:
```Classes names should be independent of namespace and should reflect what the class actually is:
- Symfony\Component\Validator\Constraints\Email should be Symfony\Component\Validator\Constraints\EmailConstraint
- Application\Service\Mail should be Application\Service\MailService
```

Jinak čerpal jsem například z http://brady.lucidgene.com/articles/good-namespaces-and-class-names , https://softwareengineering.stackexchange.com/a/75929 a https://www.ibm.com/developerworks/library/os-php-namespaces/index.html
