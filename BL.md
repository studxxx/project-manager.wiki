Modules
    Chat
        Member
            id
            name
        Message
            id
            member_id
    Comment
        Commentator
            id
            name
            email
            active
        Comment
            id
            date
            commentator_id
            content
    Blog
        Author
            id
            name
            email
            photo
            status
        Post
            id                                                            \
            author_id                                                --       OrderSaga
            title                                                         /
            status
        Category
        Tag
    Shop
        Customer
            id
            name
            email
            phone
            address
        Product
        Category
        Review
            id
            customer_id
            content
    User
        User
            id
            name
            email new UserEmailChanged(id, email) -> Mediator shop ChangeEmail(id, email)
            hash
            token
            status

=======================
User
    User
    
Work
    Members
        Group
            id
            name
        Member
            id
            name
            email
            status
    Project
        id
        name
            departments
                name
                memberships
                    member_id -> Member
                    role
    Task
        id
        project_id
        executors -> *Member
        status
        progress
==============================
Work
    Members
        Group
        Member
    Projects (/projects)
        Role ()
            Role
            Id
            Permission[]
        Project
            Project
            Department[]
            Membership[] -> Member, Departments[], Role[]
        Task
            new Task(...)
            /projects/21dc9deb-e424-4908-98de-ea621a7e0972
            /tasks/15
```php
<?php
//...
$project->addDepartment($id, 'Development');
$project->editDepartment($id, 'Development');
$project->removeDepartment($id);

$project->addMember($member, [$departmentId], [$role]);
$project->editMember($memberId, [$departmentId], [$role]);
$project->removeMember($memberId);
```

### Comments

#### var1
Work
    Projects
        Tasks
            Task
                Comment
            $task->addComment($id, $member, $date, $text);
            $task->removeComment($id);

#### var2
Work
    Projects
        Project
            Project.php
        Task
            Task.php
            TaskRepository
        Comment
            Comment.php
            CommentRepository.php
        $comment = new Comment(
            Id::next(),
            new DatetimeImmutable(),
            $member
            $task,
            $command->text
        );

> But if we want to add comments to project?

#### var3
Comment
    Comment.php
    CommentRepository.php
    new Comment(
        id,
        date,
        authorId
        entity (embedded field)
            Id,
            Type,
        text
    );

CRM
    Client
    Employee

Work
    Members
    Projects
        Project
            Project.php
        Task
            Task.php
            TaskRepository


### History

Task
    id
    project
    author
    name
    content
    progress
    status
    files
    executors

    changes = []
        Change
        [ id| actor_id| date| task_id| project_id| author| name| content|         |       | executor   | removed_executor]
        ========================================================================================================
        [ id, actor_id, date, task_id, NULL      ,       , name,        ,         ,       ,            ,                 ]
        [ id, actor_id, date, task_id,           ,       ,     ,        , progress,       ,            ,                 ]
        [ id, actor_id, date, task_id,           ,       ,     , content,         ,       ,            ,                 ]
        [ id, actor_id, date, task_id,           ,       ,     ,        ,         , status,            ,                 ]
        [ id, actor_id, date, task_id,           ,       ,     ,        ,         ,       , executor_id,                 ]
        [ id, actor_id, date, task_id,           ,       ,     ,        ,         ,       ,            , executor_id     ]

```twig
{{ change.actor_name }}

{% if change.executor_id %}
    assigned {{ change.executor_name }}
{% endif %}

{% if change.removed.executor %}
    assigned {{ change.removed.executor }}
{% endif %}
```

### Events

#### Event Dispatcher
```php
<?php
namespace demo;

class EventDispatcher
{
    private $listeners = [];

    public function addEventListener(string $name, callable $listener): void
    {
        $this->listeners[$name][] = $listener;
    }

    public function dispatch(object $event): void
    {
        foreach ($this->listeners[get_class($event)] as $listener) {
            $listener($event);
        }
    }
}

class BalanceTooSmallEvent
{
    private $balance;

    public function __construct(int $balance) {
        $this->balance = $balance;
    }
}

class AccountService
{
    /** @var EventDispatcher */
    private $dispatcher;

    public function __construct(EventDispatcher $dispatcher)
    {
        $this->dispatcher = $dispatcher;
    }

    public function withdraw(int $amount) 
    {
        $amount--;

        if ($amount < 100) {
            $this->dispatcher->dispatch(new BalanceTooSmallEvent($amount));
        }
    }
}

$dispatcher = new EventDispatcher();
$dispatcher->addEventListener(BalanceTooSmallEvent::class, static function (BalanceTooSmallEvent $event) {});
$dispatcher->addEventListener(BalanceTooSmallEvent::class, static function (BalanceTooSmallEvent $event) {});

$service = new AccountSerivce($dispatcher);

$service->withdraw(35);

```
#### Symfony Events

```php
<?php

class Handler
{
    /** @var EventDispatcherInterface */
    private $dispatcher;

    public function __construct(EventDispatcherInterface $dispatcher) {
        $this->dispatcher = $dispatcher;
    }

    public function handle(Command $command) {
        $task = new Task();
        $executor = new Member();
        $this->flusher->flush();

        $this->dispatcher->dispatch(new TaskExecutorAssigned($task->getId(), $executor->getId()));
    }
}

class TaskExecutorAssigned
{
    public $task;
    public $executor;

    public function __construct(TaskId $taskId, Member $executorId)
    {
        $this->task = $taskId;
        $this->executor = $executorId;
    }
}

class TaskExecutorRevoked
{
    public $task;
    public $executor;

    public function __construct(Task $task, Member $executor)
    {
        $this->task = $task;
        $this->executor = $executor;
    }
}

class TaskNotificationListener
{
    public function __invoke(TaskExecutorAssigned $event)
    {
        // TODO: Implement __invoke() method.
    }
}

class TaskNotificationSubscriber implements EventDispatcherInterface
{
    public static function getSubscriberEvents(): array
    {
        return [
            TaskExecutorAssigned::class => 'onAssigned',
            TaskExecutorRevoked::class => 'onRevoked',
        ];
    }

    public function onAssigned(TaskExecutorAssigned $event)
    {
        //
    }

    public function onRevoked(TaskExecutorAssigned $event)
    {
        //
    }
}
```

### API

Передача на сервер пароля и юзера - authentication
Процесс проверки прав доступа - authorization

#### Basic 
```
/api/v1/work/tasks/99

GET /api/profile HTTP/1.1                               HTTP/1.1 401 Unauthorized
Host: http://localhost:8080                             Authentication: Basic


GET /api/profile HTTP/1.1                               HTTP/1.1 200 OK
Host: http://localhost:8080                             
Authorization: Basic aasdsss=                           {"id": 25}


Authorization: Basic base64encode("user:password")      base64decode(aasdsss=)
                                                        user:password
                                                        $_SERVER['HTTP_AUTH_USER'] = 'user'
                                                        $_SERVER['HTTP_AUTH_PASSW'] = 'password'
```
#### OAuth2
```
GET /api/profile HTTP/1.1                               HTTP/1.1 401 Unauthorized
Host: http://localhost:8080                             Authentication: Bearer

GET /api/login HTTP/1.1                                 HTTP/1.1 200 OK
Host: http://localhost:8080                             
{"username": "user", "password" : "password",
"scopes": "collections, reviews, products"
}                                                       {
                                                            "token": "aasdsssssss345rfgdgd",
                                                            "user_id": 25,
                                                            "expired": 123456,
                                                            "refresh_token": "22222sddd222s"
                                                         }

GET /api/profile HTTP/1.1                               HTTP/1.1 200 OK
Host: http://localhost:8080                             
Authorization: Bearer aasdsssssss345rfgdgd              {"id": 25}

GET /api/refresh HTTP/1.1                               HTTP/1.1 200 OK
Host: http://localhost:8080                             
{"refresh_token": "22222sddd222s"}                      {
                                                            "token": "aasdsssssss345rfgdgd",
                                                            "user_id": 25,
                                                            "expired": 123456,
                                                            "refresh_token": "22222sddd222s"
                                                         }
```

###

Иногда есть случаи когда менеджеры работают с одной и той же задачей и может быть такое что при изменении данных могут
быть не валидные данные

     1                                                            2
select *  WHERE id=15                                       select *  WHERE id=15

$task->changeStatus('done');                                $task->changeStatus('help');

UPDATE status=done WHERE id=15                              UPDATE status=help WHERE id=15
    progress=100
    end_date=now

Вариант 1
Один менеджер блокирует запись пока он с ней работает
Минус таблица или строка блокируется полностью

Вариант 2
Можно реализовать более лояльную блокировку
можно реализовать версионирование запросов
Когда мы выбираем запрос он имеет какуюто версию когда мы изменяем запись наша версия меняется
и соответственно если другой менеджер обновит с той же версией запись то ему вылетит ексепшин что в задаче есть изменения
и надо обновить запись перед попыткой изменить данные

select *  WHERE id=15                                       select *  WHERE id=15
$version = 2                                                $version = 2

$task->changeStatus('done');                                $task->changeStatus('help');

UPDATE status=done version=2 WHERE id=15                    UPDATE status=help WHERE id=15
    AND version=1                                               AND version=1
    progress=100
    end_date=now                                            Тут получаем ексепшин, т.к. версия изменилась и данные не изменились
    
    
Доктрина сама умеет версионировать поэтому все что надо сделать это создать поле с аннотацией @ORM\Version()