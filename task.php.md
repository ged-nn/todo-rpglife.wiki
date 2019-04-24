## Содержит классы для работы с файлом todo.txt

* class Task_List 
* class Task

```
include_once 'task.php';

$file="todo.txt";
$task_list= new Task_List($file);
if ($task_list->task[0]->recurrence()!==false)
	$task_list->task[]=new Task($task_list->task[0]->recurrence());
$task_list->task[0]->setCompleted("Description complete");
$task_list->save();
```