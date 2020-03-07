класс прицепляется к объекту класса AGI_AsteriskManager  
и вешает на него свои обработчики событий:
```php
$this->astman->add_event_handler('state',	array($this,'evt_def'));
$this->astman->add_event_handler('newexten',	array($this,'evt_def'));
$this->astman->add_event_handler('newstate',	array($this,'evt_def'));
$this->astman->add_event_handler('newcallerid',	array($this,'evt_def'));
$this->astman->add_event_handler('newchannel',	array($this,'evt_def'));
$this->astman->add_event_handler('hangup',	array($this,'evt_hangup'));
$this->astman->add_event_handler('rename',	array($this,'evt_rename'));
```
## обработчики rename и hangup
соответственно переименовывают канал и удаляют
## обработчик def
наполняет канал данными