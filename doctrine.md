<?php

use Doctrine\Common\Annotations\SimpleAnnotationReader;
use Doctrine\Common\Cache\ArrayCache;
use Doctrine\Common\Cache\FilesystemCache;
use Doctrine\ORM\Configuration;
use Doctrine\ORM\EntityManager;
use Doctrine\ORM\Mapping\Driver\AnnotationDriver;
use Doctrine\ORM\Tools\Setup;

chdir(dirname(__DIR__));
require 'vendor/autoload.php';

$params = [
    'driver' => 'pdo_mysql',
    'user' => 'root',
    'password' => '',
    'dbname' => 'foo'
];

$prod = false;

$paths = ['src/Entity'];

######################

$config = Setup::createAnnotationMetadataConfiguration($paths, !$prod);
$em = EntityManager::create($params, $config);

######################

$config = new Configuration();

$config->setProxyDir('var/doctrine/proxy');
$config->setProxyNamespace('Proxies');
$config->setAutoGenerateProxyClasses(!$prod);

$config->setMetadataDriverImpl(new AnnotationDriver(new SimpleAnnotationReader(), $paths));

$cache = $prod ? new FilesystemCache('var/doctrine/cache') : new ArrayCache();

$config->setMetadataCacheImpl($cache);
$config->setQueryCacheImpl($cache);

$em = EntityManager::create($params, $config);

####################

class Post {
    private $id;
    private $title;
    private $text;

    public function getId()
    {
        return $this->id;
    }

    public function getTitle(): string
    {
        return $this->title;
    }

    public function setTitle($title): void
    {
        $this->title = $title;
    }

    public function getText(): string
    {
        return $this->text;
    }

    public function setText($text): void
    {
        $this->text = $text;
    }
}

##################

$post = new Post();
$post->setTitle('title');
$post->setText('text');
$em->persist($post);

$post1 = new Post();
$post1->setTitle('title');
$post1->setText('text');
$em->persist($post1);

$em->flush();

#################

// Unit of work
// toInsert = []
// toUpdate = []
// toDelete = []

// Identity Map
// $entities = [25 => post]

// Data Mapper

$post = $em->find(Post::class, 25);

$repository = $em->getRepository(Post::class);

$post1 = $repository->find(2);
$post2 = $repository->find(2); // Used Identity Map

$post1->setText('new text');
$post1->flush();

#################

$repository = $em->getRepository(Post::class);
$post1 = $repository->find(22);
$em->remove($post1);
$em->flush();
