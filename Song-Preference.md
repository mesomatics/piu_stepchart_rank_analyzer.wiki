Notation
--------
- $s$ : a song
- $Pr_s$ : the preference score <- **parameters we want to fit**
- $p$ : a pattern level
- $N_{s, p}$ : the count for the song $s$, pattern $p$
- $S_p$ : the set of songs having pattern $p$

Model
----
$$\frac{N_{s, p}}{\sum_{s' \in S_p} N_{s', p}} \approx \frac{Pr_s}{\sum_{s' \in S_p} Pr_{s'}}$$

The left hand side can be obtained from the data -> label

The right hand side comes from trainable parameters.

Since the system is homogeneous, we add the unit norm constraint.