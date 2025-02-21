### Context

La navigation est gérée dans MainScreen.kt. La liste des pages (view, écrans jsp comment appeler ça) est déclarée dans l'enum `MainScreen`.

### Détails

Le composant `MainApp` est divisé en 3 parties :
1. La `MainAppBar`, qui est la barre du haut et qui n'apparaît pas sur les pages de login et de register.
2. Le `NavHost`, qui permet d'afficher le contenu des pages.
3. La `MainBottomBar`, qui apparaît pour naviguer entre les pages principales.

Lors de la connexion, on réinitialise la stack de navigation à zéro avec la fonction `navigateWithClearingStack(navController: NavHostController, screenToNavigate: MainScreen, screenToPop: MainScreen? = null)`.

Il en va de même lorsque l'on navigue entre les pages principales. Si une page doit avoir des "sous-pages", il suffira de naviguer normalement avec `navController.navigate(NOM_DE_LA_PAGE)` et une flèche de retour apparaîtra dans la top bar.