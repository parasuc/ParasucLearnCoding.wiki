###说明description
namespace App\Http\Controllers;

Of course, just like plain PHP views, Blade views may be returned from routes using the global view helper function:
_public function showProfile($id)_
    _{_
        _return view('user.profile', ['user' => User::findOrFail($id)]);_
    _}___