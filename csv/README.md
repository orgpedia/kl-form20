# kl: booth-wise votes as CSV

Every candidate's votes at every polling station, read from the Form 20s (the final result sheets) of the elections from 2014 on.
Made by `ecform20 csv`; do not edit by hand.

    csv/index.csv                              a line an election: Forms, stations, how many are verified
    csv/<election>/summary.csv                 a line a constituency: stations, the checks, the source's URL
    csv/<election>/<state>.<election>.<unit>.csv   a constituency: a line a polling station, a column a candidate
    csv/<election>/<state>.<election>.votes.csv.gz   the whole election: a line a station and candidate

`check` is the constituency's, all its stations together against the Election Commission's machine votes (orgpedia/ec-stats): `pass`; `near`, all candidates
together within 1%; `fail`; `cannot`, with why in summary.csv. A failing constituency is written too, and says so on every line.
`adds_up` is the station's own: its candidates add up to the printed total (empty where the Form prints none). A candidate's name and party are the Commission's
where the votes tell which candidate a column is, else the name printed on the Form, else candidate_<n>.

Read by machine, many of them from scans, and not proofread: use `check` and `adds_up`. The official figures are the Election Commission's.
