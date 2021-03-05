When detecting a fatal problem, the Pilot assigns an error code and informs the server. Aside from the numerical code itself, it also reports the error meaning and a more detailed error diagnostics. The current range of error codes are listed in the [Pilot 2 wiki](https://twiki.cern.ch/twiki/bin/view/PanDA/Pilot2ErrorCodes).

+-------+----------+------+
| Table Headings   | Here |
+-------+----------+------+
| Sub   | Headings | Too  |
+=======+==========+======+
| cell  | column spanning |
+ spans +----------+------+
| rows  | normal   | cell |
+-------+----------+------+
| multi | * cells can be  |
| line  | * formatted     |
| cells | * paragraphs    |
| too   |                 |
+-------+-----------------+

==========  ============  =======================  ================================= 
Error code  Acronym       Meaning                Note
==========  ============  =======================  =================================
1008        GENERALERROR  General pilot error, consult batch log  ..
1098        NOLOCALSPACE  Not enough local space  Error code is set e.g. by job monitoring, also if copytool command fails (if "No space left on device" is found in command output).
==========  ============  =======================  =================================
