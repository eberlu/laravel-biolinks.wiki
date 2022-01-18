As rotas da aplicação estão segregadas em dois arquivos no diretório routes: o **dash.php** e **web.php**.

No primeiro estão as rotas da dashboard do usuário, que pode ser acessada pelo caminho e prefixo de url **/dash**

No arquivo web.php, está a rota responsável por renderizar o perfil do usuário que pode ser acessado pela raiz da aplicação seguido do **domínio escolhido pelo usuário no dashboard ou através do código de acesso criado automaticamente ao criar o usuário** 


Código responsável por criar o código no modelo de perfil:

       protected static function boot() {
           parent::boot();

           static::creating(function($model) {
               $model->code = substr(Str::uuid(), 0, 8);
           });
        }

Rota do perfil:

    Route::get('/{code?}', GetProfileByURL::class)->name('profile');

Ação responsável pela busca do perfil por código ou URL(domínio):

    <?php

    namespace App\Actions;

    use Lorisleiva\Actions\Concerns\AsAction;
    use App\Models\User\Profile;

    class GetProfileByURL
    {
        use AsAction;

        public function handle(Profile $profile, $code)
        {
            return $profile
            ->where('code', $code)
            ->orWhere('url', $code)
            ->with('links', function($q) {
                return $q->orderBy('created_at', 'desc');
             })
             ->firstOrFail();
        }

        public function htmlResponse($profile)
        {
            return view('profile', compact('profile'));
        }
    }
