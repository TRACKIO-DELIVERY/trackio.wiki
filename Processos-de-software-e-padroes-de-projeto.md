# Processos de software utilizados

Aplicamos apenas alguns dos conceitos de metodologias ágeis para construir nosso processo. Definimos tasks e um periodo de tempo, com reuniões semanais para discutir o andamento e novas tasks. Utilizamos pull requests para avaliação do código a ser mergeado. Nem tudo foi seguido a risca.

# Padrões de projeto

## MVC
Foi usado em ambos os serviços, order service com django e tracking service com express. Mantendo padrão de controllers, views e models que os frameworks já seguem.

## Singleton
Também já usada na maior parte dos frameworks, mas no tracking service em especifico. Criamos um construtor global do servidor socket para operações.