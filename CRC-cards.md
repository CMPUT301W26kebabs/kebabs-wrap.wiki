<html>
<body>
<!--StartFragment--><h1 data-start="658" data-end="691">System Architecture – CRC Cards</h1>
<h2 data-start="693" data-end="704">Overview</h2>
<p data-start="706" data-end="958">This document defines the responsibilities and collaborators of the core classes in the Event Management system. The system follows separation of concerns by dividing responsibilities between entity classes, business logic managers, and service layers.</p>
<hr data-start="960" data-end="963">
<h2 data-start="965" data-end="982">Entity Classes</h2>
<h3 data-start="984" data-end="993">Event</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Responsibilities | Collaborators
-- | --
Maintain core event attributes (name, dates, capacity limits). | —
Manage the waiting list (add, remove, and organize entrants). | Entrant
Maintain entrant state lists (selected, enrolled, declined). | Entrant
Provide event data to persistence layer. | FirebaseRepository

</div></div><!--EndFragment-->
</body>
</html>