# Relaciones

## Relacion 1 a 1

. En este ejemplo vamos hacerlo con el usuario y el telefono. Un usuario puede tener un unico telefono y un telefono puede tener un unico usuario

. Para ello vamos a crear un nuevo modelo ya que en este caso el modelo User lo tenemos y ahora vamos a crear un modelo llamado Phone

---

```cmd
php artisan make:model --migration
```

---

. En el modelo colocamos lo mismo:

---

```php
class Phone extends Model
{
    protected $guarded = []
}

```

---

. En la migracion del Phone

---

```php
        Schema::create('phones', function (Blueprint $table) {
            $table->id();
            $table->unsignedInteger('prefix');
            $table->unsignedInteger('phone_number');
            $table->unsignedInteger('user_id'); //vinculacion con el User
            $table->timestamps();
        });
```

---

. Hacemos la migracion

---

```cmd
php artisan migrate
```

---

### Generar la relacion

. En el modelo user vamos a definir la relacion por la convencion de laravel

---

```php
    Use Illuminate\Database\Eloquent\Relations\HasOne;

    public function Phone() : HasOne {
        return $this->hasOne(Phone::class);
    }
```

---

O especificarle mas campos

-   El modelo al que va a estar vinculado
-   El modelo Phone contiene un user_id
-   Y al modelo User lo identificas por id

---

```php
    Use Illuminate\Database\Eloquent\Relations\HasOne;

    public function Phone() : HasOne {
        return $this->hasOne(Phone::class, 'user_id', 'id');
    }
```

---

-   Ahora toca al Phone
    El que tiene la clave foranea en este caso Phone pertenece y el que no la tiene HasOne

---

```php
use Illuminate\Database\Eloquent\Relations\BelongsTo;

  public function Phone() : HasOne {
        return $this->hasOne(Phone::class);
    }
```

---

-   Ejemplo y al mostrar una vista lo que tendriamos que hacer es lo siguiente
    El phone ese sale de la funcion que hicimos en el modelo de User.php

---

```php
<div>
    <h3>{{ $user->phone->prefix }}</h3>
    <h3> {{ $user->phone->phone_number }} </h3>
</div>
```

---

-   Al igual haciendo esto si hariamos lo inverso mostrando un index con compact('phone')

---

```php
<div>
    <h3>{{ $phone->user->name }}</h3>
    <h3> {{ $phone->user->email }} </h3>
</div>
```

---

-   En api si creamos un UserResource

---

```php
public function toArray($request){
 return [
    'id' => $this->id,
    'name' => $this->name,
    'email' => $this->email,

    // Devuelve todo el registro del phone
    'phone' => $this->phone

       // O devolver algo específico
     'phone' => '('.$this->phone->prefix.')'.$this->phone->phone_number
 ]

}
```

---

. Asi se veria representado en un json

---

```json
{
    "id": 1,
    "name": "Carlos",
    "email": "carlos@gmail.com",
    "passport": {
        "id": 10,
        "passport_number": "A12345678",
        "country": "Argentina",
        "expires_at": "2030-01-01"
    }
}
```

---

## Relacion 1 a muchos

-   Ahora en este ejemplo un usuario va a poder tener muchos telefonos asociados y un telefono va a tener solo un usuario

-   Por lo tanto el modelo de phone se va a quedar igual

---

```php
use Illuminate\Database\Eloquent\Relations\BelongsTo;

  public function user() : BelongsTo {
        return $this->belongsTo(User::class);
    }
```

---

-   En cambio en el modelo del user

---

```php
Use Illuminate\Database\Eloquent\Relations\hasMany;

    public function Phones() : HasMany {
        return $this->HasMany(Phone::class);
    }
```

---

-   Entonces ahora en una vista de blade tendriamos lo siguiente

---

```php
   <div>
    @foreach($user->phone as $phone){
        <ul>
            <li>{{ $phone->prefix }} {{ $phone->phone_number }}</li>
        </ul>
    }
    @endforeach
   </div>
```

---

. Y en el caso de mi api tendriamos que hacer lo siguiente en el resources

---

```php
  public function toArray($request){
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'phones' => $this->phones
    ]
  }
```

---

. En un caso grafico de json nos devolveria lo siguiente:

---

```json
{
    "id": 1,
    "name": "example1",
    "email": "example@gmail.com",
    "phones": [
        {
            "id": 1,
            "prefix": "30",
            "phone_number": "43536645634",
            "user_id": 1,
            "created_at": "2023-03",
            "updated_at": "2023-03"
        },
        {
            "id": 2,
            "prefix": "353",
            "phone_number": "453634563453",
            "user_id": 1,
            "created_at": "2023-03",
            "updated_at": "2023-03"
        }
    ]
}
```

---

## Muchos a Muchos

-   En este ejemplo vamos a tomar usuario y roles. Un usuario podria tener muchos roles, y un rol puede contener muchos usuarios distintos

. Vamos a tener que crear un modelo con su migracion hacia Role

---

```php
public function up(){
    Schema::create('roles', function(Blueprint $table){
        $table->id();
        $table->string();
        $table->timestamps();
    })
}

```

---

. Luego migramos con un php artisan migrate

. En el modelo de roles podemos el tipico guarded y la relacion

---

```php
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model {
    use HasFactory;

    protected $guarded = []
}

//Si es que respetamos toda la convencion de nombres, con withPivout nos traemos la informacion aidcional de added_by no es obligatorio ponerlo solo si lo queremos mostrar
public function users():BelongsToMany{
    return $this->belongsToMany(User::class)->withPivot();
}

//Esto siempre y cuando no respetamos la estructura de nombres
//modelo, tabla de relacion, clave foranea de user, clave foranea de la otra tabla
public function users():BelongsToMany{
    return $this->belongsToMany(User::class, 'role_user', 'user_id', 'role_id');
}

```

---

-   Y en el modelo de user agregamos lo siguiente

---

```php
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class User extends Model {
    use HasFactory;

    protected $guarded = []
}


public function roles():BelongsToMany{
    return $this->belongsToMany(Role::class)->withPivot();
}

```

---

. Cuando hacemos un muchos a muchos necesitamos establecer una tabla de paso nosotros vamos a vincular la tabla usuario con el modelo rol a traves de una tabla de paso donde vamos a ir indicando que roles estan asociados a que usuario

---

```cmd
php artisan make:migration create_role_user_table

```

---

-   En la migracion tendremos que poner lo siguiente: Cabe destacar que podemos agregar si queremos mas campos adicionales

---

```php
public function up(){
    Schema::create('role_user', function(Blueprint $table){
        $table->id();
        $table->unsignedInteger('role_id');
        $table->unsignedInteger('user_id');
        $table->string('added_by')->nullable(); // campo opcional
        $table->timestamps();
    })
}

```

---

. Ahora suponete que generamos varios seeders tanto de User como de Role
User
id: 1,
name: "cristian",
email: crisludue5@gmail.com

id: 2,
name: "Stefania",
email: "steffif-morales@gmail.com"

id: 3,
name: "Micaela",
email: "lafleki06@gmail.com"

Role
id: 1,
name: "admin"

id: 2,
name: "staff"

id: 3,
name: "user"

id: 4,
name: "guest"

Role_user
role_id: 1,
user_id: 1,
added_by: "vas a ser admin"

role_id: 3,
user_id: 3,
added_by: "vas a ser user"

role_id: 4,
user_id: 2,
added_by: "vas a ser invitado"

role_id: 2,
user_id: 3,
added_by: "vas a ser tambien staff"

role_id: 2,
user_id: 1,
added_by: "vas a ser tambien staff"

. Ahora si en una vista BLADE queremos ver esos roles podemos hacer

---

```php
<h1>{{ $user->name }} Roles:</h1>
<ul>
    @foreach($user->roles as $role)
        <li>{{$role->name}} Added By: {{ $role->pivot->added_by }}</li>
    @endforeach

</ul>
```

---

-   Y en la api en los resoucers hariamos esto:

---

```php
public function toArray($request){
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'roles' => $this->roles,
    ]
}
```

---

. Representacion en Json

UN USUARIO CON SUS ROLES

---

```json
{
    "id": 1,
    "name": "Cristian",
    "email": "crisludue5@gmail.com",
    "roles": [
        {
            "id": 1,
            "name": "admin",
            "pivot": {
                "user_id": 1,
                "role_id": 1,
                "added_by": "vas a ser admin"
            }
        },
        {
            "id": 2,
            "name": "staff",
            "pivot": {
                "user_id": 1,
                "role_id": 2,
                "added_by": "vas a ser tambien staff"
            }
        }
    ]
}
```

---

UN ROL CON SUS USUARIOS

---

```json
{
    "id": 2,
    "name": "staff",
    "users": [
        {
            "id": 3,
            "name": "Micaela",
            "email": "lafleki06@gmail.com",
            "pivot": {
                "role_id": 2,
                "user_id": 3,
                "added_by": "vas a ser tambien staff"
            }
        },
        {
            "id": 1,
            "name": "Cristian",
            "email": "crisludue5@gmail.com",
            "pivot": {
                "role_id": 2,
                "user_id": 1,
                "added_by": "vas a ser tambien staff"
            }
        }
    ]
}
```

---

## TRUTH (Relacion de paso) DE 1 A 1

. Tenemos la tabla Usuario y la de Telefono a esta relacion podriamos agregarle una tercer tabla los datos de la tarjeta sim asociados al telefono. Nuestro usuario estaria relacionado con el telefono y el telefono con la tarjeta sim, pero no existe una relacion entre nuestro usuario y la tarjeta sim, el usuario no podria ver la inforemacion de la tarjeta sim asociada. Solo se le aplica a relaciones 1 a 1 y 1 a muchos

. Creamos el modelo con su migracion de la sim

---

```php
        use use Illuminate\Database\Eloquent\Relations\BelongsTo;

    class Sim extends Model {
        use HasFactory;

        protected $guarded = []

        public function phone():BelongsTo{
            return $this->belongsTo(Phone::class);
        }
    }
```

---

. Y en la migracion ponemos:

---

```php
  public function up(){
    Schema::create('sims', function(Blueprint $table){
        $table->id();
        $table->string('serial_number');
        $table->string('company');
        $table->unsignedInteger('phone_id');
        $table->timestamps();
    })
  }
```

---

. En nuestro modelo de phone tendriamos

---

```php
    use use Illuminate\Database\Eloquent\Relations\HasOne;

    class Phone extends Model {
        use HasFactory;

        protected $guarded = [];

        public function sim(): HasOne{
            return $this->hasOne(Sim::class);
        }
    }
```

---

. Ahora vamos hacer que el usuario pueda tener la informacion de la sim mediante un truth

---

```php
    use use Illuminate\Database\Eloquent\Relations\HasOneThrough;

   public function phoneSim(): HasOneThrough{
    return $this->hasOneThrough(Sim::class, Phone::class);
   }
```

---

. Y en mi vista de blade ya podriamos ver la informacion de la siguiente forma ejemplo

---

```php
    <div>
        <h3>{{ $user->phoneSim->company }}</h3>
    </div>
```

---

## TRUTH (Relacion de paso) DE 1 A Muchos

En este caso un usuario puede tener muchos telefonos, y a la vez un telefono puede tener muchas sims

-   En el modelo del telefono tendriamos

---

```php
    use use Illuminate\Database\Eloquent\Relations\HasMany;

 class Phone extends Model {
    use HasFactory;

    protected $guarded = [];

    public function sim():HasMany{
        return $this->hasMany(Sim::class);
    }
 }
```

---

-   Y en el modelo de usuario

---

```php
    use use Illuminate\Database\Eloquent\Relations\HasManyThough;

 class Phone extends Model {
    use HasFactory;

    protected $guarded = [];

    public function phoneSims():HasManyThough{
        return $this->hasManyThough(Sim::class, Phone::class);
    }
 }
```

---

## POLIMORFICAS 1 a 1

Este tipo de relaciones son dinamicas ejemplo una imagen, y un usuario que quiere poner una foto de perfil a su perfil y un post que tambien se le puede poner una imagen entonces es una user_id o la otra post_id puede estar asociada a tipos o a post

-   Hacemos un model de Post junto a su migration

---

```php
public function up(){
    Schema::create('posts', function(Blueprint $table){
        $table->id();
        $table->string('name');
        $table->string('description');
        $table->timestamps();
    })
}
```

---

-   Luego hacemos el modelo de la Image junto a su migration

---

```php
public function up(){
    Schema::create('posts', function(Blueprint $table){
        $table->id();
        $table->string('url');
        $table->unsignedBigInteger('imageable_id');
        $table->string('imageable_type');
        $table->timestamps();
    })
}
```

---

-   Ahora en el modelo de Image vamos a poner lo siguiente, con eso le vamos a decir que va a estar relacionado con un tipo que va a ser dinamico

---

```php
    use use Illuminate\Database\Eloquent\Relations\MorpTo;

class Image extends Model {
    use HasFactory;

    protected $guarded = [];

    public function imageable():MorphTo{
        return $this->morphTo();
    }
}
```

---

-   Ahora vamos al modelo User y Post que van a estar usando esta relacion

---

```php
    use use Illuminate\Database\Eloquent\Relations\MorphOne;

class Post  extends Model {
    use HasFactory;

    protected $guarded = [];

    public function image():MorphOne{
        return $this->morphOne(Image::class, 'imageable');
    }
}
```

---

-   Modelo user lo mismo

---

```php
    use use Illuminate\Database\Eloquent\Relations\MorphOne;

class User  extends Model {
    use HasFactory;

    protected $guarded = [];

    public function image():MorphOne{
        return $this->morphOne(Image::class, 'imageable');
    }
}
```

---

## POLIMORFICAS 1 a muchos

-   Vamos a ser el mismo ejemplo pero esta vez que un usuario pueda tener muchas imagenes o pueda publicar muchas imagenes al igual que el post que pueda contener varias imagenes

-   Toda la estructura seguiria igual tanto las migraciones como el modelo de Image lo que cambiaria es:

---

```php
    use use Illuminate\Database\Eloquent\Relations\MorphMany;

class Post  extends Model {
    use HasFactory;

    protected $guarded = [];

    public function image():MorphMany{
        return $this->morphMany(Image::class, 'imageable');
    }
}
```

---

---

```php
    use use Illuminate\Database\Eloquent\Relations\MorphMany;

class User  extends Model {
    use HasFactory;

    protected $guarded = [];

    public function image():MorphMany{
        return $this->morphMany(Image::class, 'imageable');
    }
}
```

---

## POLIMORFICAS muchos a muchos

Ejemplo vamos a tener una tabla post y los post van a contener diferentes tags pero a su vez vamos a tener otro modelo videos van a poder contener etiquetas vamos a tener la tercer tabla que va a ser tags que va a estar relacionado al post o al video

-   Vamos a tener que crear un modelo Post con su migracion
-   Vamos a tener que crear un modelo Video con su migracion
-   Vamos a tener que crear un modelo Tags con su migracion

-   Y creamos una migracion llamada create_taggables_table, y en su migracion tendra lo siguiente

---

```php
public function up(){
    Schema::create('taggables', function(Blueprint $table){
        $table->id();
        $table->unsignedBigInteger('tag_id');
        $table->unsignedBigInteger('taggable_id');
        $table->unsignedBigInteger('taggable_type');
        $table->timestamps();
    })
}
```

---

-   Hacemos la migracion de esa tabla php artisan migrate

-   En el modelo de Post

---

```php
use use Illuminate\Database\Eloquent\Relations\MorpMany;
use use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Post extends Model {
    use HasFactory;

    protected $guarded = [];

    public function image():MorphMany{
        return $this->morphMany(Image::class, 'imageable');
    }

    public function tags():MorphToMany{
        return $this->morphToMany(Tag::class, 'taggable');
    }
}
```

---

-   En el modelo de los videos

---

```php
use use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Video extends Model {
    use HasFactory;

    protected $guarded = [];

    public function tags():MorphToMany{
        return $this->morphToMany(Tag::class, 'taggable');
    }
}
```

---

Y el tag que va a ser el elemento polimorfico

---

```php
use use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Video extends Model {
    use HasFactory;

    protected $guarded = [];

    public function posts():MorphToMany{
        return $this->morphedByMany(Post::class, 'taggable');
    }

     public function videos():MorphToMany{
        return $this->morphedByMany(Post::class, 'taggable');
    }
}
```

---
