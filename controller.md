
================
-> Apache/Nginx
    $_GET
    $_POST
    $_FILES
    $_COOKIES
    $_SERVER

index.php

$kernel = new HTTP\Kernel();
$request = new Request($_GET, $_POST, $_FILES, $_COOKIES, $_SERVER);
$response = $kernel->handle($request);
echo $response->getContent();

class Kernel
{
    private $router;

    function handle(Request $request)
    {
        $controller = $this->router->parse($request);
        $response = $controller($request);
        return response;
    }

}

class SignupController
{
    public function action(Request $request): Response
    {
        $form = new SignupForm($validator);

        $form->load($request);
        if ($form->isSubmitted() && $form->isValid()) {
            $user = new User(
                $message['email'],
                $hasher->hash($message['password'])
            )

            $em->persist($user);
            $em->flush();
            $mailer->send();

            $this->addFlash('success', 'post.created_successfully');
            return $this->redirectToRoute('home');
        }
        return $this->render('signup.html.twig',[
            'form' => $form->createView()
        ]);
    }
}

================
================
================
================
================
================
================
PHP CLI

$argv;
$argc;

bin/console

$input = new Input($argv);


================
RabbitMQ

{
    name: "signup",
    data: {
        username: studxxx
        password: 123123
    }
}

bin/worker

while ($message = $queue->read()) {
    $handler = $handlerResolver->resolve($message);
    $handler($message);
}

class SignupHandler
{
    function handle(array $message): Response
    {
        ...
        $user = new User(
            $message['email'],
            $hasher->hash($message['password'])
        )

        $em->persist($user);
        $em->flush();
        $mailer->send();
    }
}

============================

class SignupDTO
{
    public $email;
    public $password;
}

class SignupSerivce
{
    function signup(SignupDTO $dto)
    {
        $user = new User(
            $message['email'],
            $hasher->hash($message['password'])
        )

        $em->persist($user);
        $em->flush();
        $mailer->send();
    }
}
----------------------------
Web
---
class SignupController
{
    public function action(Request $request): Response
    {
        $dto = new SignupDTO();
        $form = new SignupForm($validator, $dto);

        $form->load($request);
        if ($form->isSubmitted() && $form->isValid()) {
            $service->signup($dto);

            $this->addFlash('success', 'post.created_successfully');
            return $this->redirectToRoute('home');
        }
        return $this->render('signup.html.twig',[
            'form' => $form->createView()
        ]);
    }
}

API
---



CLI
---



RMQ
---

class SignupHandler
{
    function handle(array $message): Response
    {
        ...

        $service->signup($dto);
    }
}