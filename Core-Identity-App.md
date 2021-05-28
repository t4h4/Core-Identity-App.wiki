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
Commit: [Member roles has been created.](https://github.com/t4h4/Core-Identity-App/commit/d454b2f5bdeb74b7029670c0724531227a3586e1)
* Rollerin görüntülendiği sayfa ve rol oluşturma sayfası oluşturuldu.
* Rol oluşturmada Id kullanılmadığı halde kullanıcının rolünü güncellemek, değiştirmek için RoleViewModel'e Id eklendi. 
````c#
public string Id { get; set; } // guncelleme yapabilmek icin id'ye ihtiyac var. kullanicinin rolunu degistirmek icin. kullaniciya gosterilmeyecek.
````
Commit: [User role update added.](https://github.com/t4h4/Core-Identity-App/commit/ba844588e312d08085c7267cbfd1eba3f76ab60b)
* public IActionResult RoleUpdate(string id) ile güncellenilecek rol, ilgili view ekranına gönderildiğinde; IdentityRole ve RoleViewModel property'lerinin eşlenmesi lazım. 
````c#
public IActionResult RoleUpdate(string id)
        {
            AppRole role = roleManager.FindByIdAsync(id).Result;

            if (role != null)
            {
                return View(role.Adapt<RoleViewModel>()); // mapster yardimiyla ayni isimlere sahip propertyler otomatik eslenecek. IdentityRole'de de name ve id var, RoleViewModel'de de name ve id var esleniyor. esliyoruz cunku olusturdugumuz guncelleme sayfasi RoleViewModel yapisiyla olusturulacak.
            }

            return RedirectToAction("Roles");
        }
````
* RoleUpdate.cshtml ekranında Id kullanıcıya gösterilmeyeceğinden dolayı hidden işaretlendi. 
````cshtml
<input type="hidden" asp-for="Id" /> @*id gosterilmeyecegi icin hidden. ama kullanici submit ettiginde id yakalanacak.*@
````
Commit: [Assigning roles to member users.](https://github.com/t4h4/Core-Identity-App/commit/f5e592d18b608f61ac264dafdb7758f2f0fe4c29)

* Üye kullanıcılara rol atama ve rol kaldırma işlemlerinin yapıldığı endpoint hazırlandı. 

Commit: [AspNetUserClaims based authorization](https://github.com/t4h4/Core-Identity-App/commit/0b43724b6e1218ab4019528355ff90c6e0ffecbb)
* Kullanıcıların yalnızca ilgili içeriğe 30 gün boyunca erişebilme imkanını sağlayan bir yapı oluşturuldu.
