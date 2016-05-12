###说明description
namespace App\Http\Controllers;

#Of course, just like plain PHP views, Blade views may be returned from routes using the global view helper function:
> public function showProfile($id)
>     {
>         return view('user.profile', ['user' => User::findOrFail($id)]);
>     }