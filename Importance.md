Importance is a derived field based on the priority, due date and the fact whether a task is 'starred'. Those who used the [Toodledo](http://www.toodledo.com/info/help.php?sel=53) task manager may recognize this. The metric is defined as *2 + P + S + D* where:

* P is the priority (A=3, B=2, C=1, otherwise value 0).
* S is 1 if the task is starred. This is an attribute used within Toodledo to raise extra attention to a certain task, the importance value would be increased by one. You can emulate this in your todo.txt file by adding the star:1 tag to your item.
* D depends on the due date:
    * 0 there is no due date or more than 14 days ahead in the future;
    * 1 if the due date is within 7 and 14 days;
    * 2 if the due date is within 2 and 7 days;
    * 3 if the due date is tomorrow;
    * 5 if the due date is today;
    * 6 if the task is overdue.

### Average importance

topydo takes the calculation of the importance value a step further by taking [[dependencies|dep (subcommand)]] into account. The idea is that items gain more importance if they have important parent items.

The average importance of a todo item is defined by taking the average of the importance value of the item itself and the importance values of all its parent items (direct and indirect parents).

It may be the case that the average importance is lower than the item's own importance. This may happen if a high priority item has low priority parent items. In that case, the normal importance value is used.

#### Example

Consider this todo.txt file:

    (A) Foo id:1
    (D) Bar
    (D) Baz p:1

The normal importance values are 5, 2 and 2 respectively. However, *Baz* is a child item of the important item *Foo*. Therefore, the average importance of *Baz* is (5+0)/2 = 2.5. This makes *Baz* more important than *Bar*.

### Sorting

Importance can be used when sorting a todo.txt file. This is done by the `importance` and `importance-avg` keywords in a [[sort expression|sort expressions]].

One of the factors that determines the importance is the due date. If you happen to use topydo in a 9-5 job from Monday to Friday, you might want to ignore the weekends in the calculation, such that Monday is considered the next day when calculating importance on a Friday. Set the option `ignore_weekends` in the [[configuration]] file to `1` to enable this behavior.