1. ~Should Entity properties be nullable? done~
2. ~Where should the MemberLimitExceededEvent be created? Is it necessary to have a event like this as it does not affect the state of the object? not needed~
3. ~We have a general Update endpoint for tennis club. How should we implement this as we did only plan to have a TennisClubSubscriptionTierChangedEvent. Should we split updating the name and the subscription tier?
4. When a Member is created we create a MemberCreatedEvent and save it in the database. How do we add the MemberId to the MemberIds List in the Tennis Club? keep it as we have it now~
5. With our current event count check --> What happens if we have 3 events and want to add them one after another?
6. Can we use a concurrency token to let postgresql handle the problem for us? [https://www.npgsql.org/efcore/modeling/concurrency.html?tabs=data-annotations](https://www.npgsql.org/efcore/modeling/concurrency.html?tabs=data-annotations)

DeleteTennisClub? locked/unlocked/deleted in status


Events auf Redis publishen -> von Redis lesen -> Read Model aufbauen -> Sicherstellen dass es gepublished wurde.
Process wird immer aufgerufen und es entscheidet dann ob es ein Event zurück gibt oder nicht.


Detailed explanation for question 5 and 6:

Wir prüfen jetzt in da Append ob da eventCount deam expectedEventCount entspricht. Da expectedEventCount isch da count bevors aktuelle event appended wird. Wenn da count ned stimmt werfa ma a exception, wenn er stimmt wirds event appended/gspeichert. Jetzt isch folgendes problem, wenn ma zwoa requests hond zur glicha zit und request 1 rüaft a process uf dia sega ma 2 events zruck gibt denn erwartets bam ersta event speichern dass ma aktuell 1 event in da datenbank hond und wenns denn s zweite speichert dass 2 in da datenbank sind. Wenn zur glicha zit da andere request kummt und 1 event speichern will und zur glicha zit da event count us da datenbank usliast wie da erste request und oh 1 event in da datenbank erwartet denn passts jo für dean oh. Denn speichert Request 1 sin erstes event und request 2 speichert sin event. Request 1 will jetzt sin zweites event speichern aba da event count stimmt num. Also failed s speichern vom zweita event. Jetzt müssa ma jo im Application service wieder mit transaction rollback des erste event us da datenbank hola oda?
Problem 2: Request 1 und Request 2 wollen beide je 1 Event speichern. Beide leasan zur glicha zit da aktuelle event count der 1 isch was für beide passt. Jetzt schriebt Request 1 sind event ind datenbank und request 2 jo oh weil da event count hot jo passt beim leasa. Dadurch dass der check jo im repo in da Append Methode passiert künna ma jo nochm save ned nommol da count prüfa was ma jo müsstan damit ma merken he da eventCount hot sich um 2 und ned um 1 erhöht. Des müsstan jo beide Requests die ihna ko sind merka und an rollback macha
Bei Problem 2 brucha ma jo wieder die alte lösung im Application Service wo ma da event count prüfen damit ma nochm speichern vom event eaba nommol da event count prüfen


Sending Email
If the redisreader gets an event that triggers it to send an email do we have to check if the email was already sent because the event could arrive more than one times?
Can we just save the ID of the events we already processed in the readside? 