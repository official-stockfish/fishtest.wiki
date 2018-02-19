_This experimental page is a directory of ideas for continuous evaluation improvement of Stockfish, as the suggestions and analysis emerge from the discussion on the Fishcooking forum. Each entry will have a **one-line description of the idea**, maybe a diagram or two and a link to the complete thread in the forum. The aim is to provide developers with a sort of catalog of hot research topics, where they can find concrete ideas for coding eval improvement in Stockfish._

_We shall try to keep ideas classified as much as possible, regrouping similar forum threads together, etc._

* **increase the malus for pawns and bishops when the position has an exchange imbalance** https://groups.google.com/forum/?fromgroups=#!topic/fishcooking/TuRJ7y46X-o

If bishop for the side up the exchange is blocked or hindered by own pawns. Furthermore it can be wise to place pawns and minor pieces on the opposite color to the opposing bishop. Essentially rendering the bishop passive with no prospects in the near future.

 ![](https://cdn.pbrd.co/images/H856eyY.png) ![](https://cdn.pbrd.co/images/H857f0h.png) ![](https://cdn.pbrd.co/images/H8h2iL9.png)

_I think that the diagrams are too big, three diagrams per line would fit better. And maybe trying the blue diagrams of https://hxim.github.io/Stockfish-Evaluation-Guide/ too for a comparison? (SN)_

