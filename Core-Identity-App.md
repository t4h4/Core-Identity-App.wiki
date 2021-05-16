Commit: [Admin page has been designed.](https://github.com/t4h4/Core-Identity-App/commit/8caa40e872380b13325982c63eed2145bcc5c642)
* Üye kullanıcıların yetkisi olmadığı sayfalara yaptığı giriş denemelerinde yönlendirileceği path, Startup.cs dosyasında belirtildi. 
````c#
opts.AccessDeniedPath = new PathString("/Member/AccessDenied"); // uye kullanici yetkisiz oldugu sayfaya girmeye calistiginda buradaki path'e yonlendirilip, bilgilendirilecek.
````
* RoleManager<AppRole> BaseController yapısına eklendi. 
````c#
public BaseController(UserManager<AppUser> userManager, SignInManager<AppUser> signInManager, RoleManager<AppRole> roleManager=null) // role manager member controller ve home controller'da kullanilmadi. bu sebeble kullanilmayan yerlerde programin patlamamasi icin null belirlendi. sadece kullanilan yerlerde role manager dolacak.
````
* AdminController yapısında signInManager kullanılmayacağından BaseController yapısıyla arasındaki ilişki patlamaması için parametre null gönderildi. 
````c#
public AdminController(UserManager<AppUser> userManager, RoleManager<AppRole> roleManager) : base(userManager, null, roleManager) // signInManager istiyor lakin burada kullanmaya gerek yok o yuzden null giriyoruz.
````