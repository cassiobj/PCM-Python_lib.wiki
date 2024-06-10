== pcm_get_poid_numberFunction ==

The '''pcm_get_poid_number''' function is part of a Python extension for Oracle BRM. It returns number from poid number.

=== Description ===

The '''pcm_get_poid_number''' will return number from poid number.

=== Parameters ===

* '''poid''': complete poid in string format.

=== Return Value ===

Long number with id number from Orable BRM poid number.

The function returns null case database number not found.

In case of an error, the `error` exception is raised.

=== Usage ===

```
import PCMPy
...
...
...

database =  PCMPy.pcm_get_poid_number("0.0.0.1 /invoice 226060 0")

print(database)

```

Returns 226060 