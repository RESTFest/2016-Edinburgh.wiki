<table>
  <tr>
    <td valign="top" width="20%">
     <img src="http://www.inf.usi.ch/research/sites/default/files/photos/CesarePautasso-avatar.jpg" width="100%"/>
    </td>
    <td valign="top">
      <p>Cesare Pautasso is associate professor at the USI Faculty of Informatics. He's interested in RESTful business process management, atomic distributed transactions over REST APIs and RESTful conversation patterns and <a href="https://leanpub.com/email-antipatterns">email anti-patterns</a></p>
    </td>
    <td valign="top">
      <ul>
        <li><a href="http://twitter.com/pautasso" title="Twitter">@pautasso</a></li>
        <li><a href="http://pautasso.info" title="Home page">pautasso.info</a></li>
        <li><a href="http://github.com/pautasso" title="GitHub">github.com/pautasso</a></li>
      </ul>    
    </td>
  <tr>
</table>

<h3>Proposed Talks</h3>



<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left"><a name="conversation">RESTful Conversation Patterns</a></th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top">1 hour (including discussion)</td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">RESTful conversations are a sequence of multiple HTTP request-response interactions. During a conversation, clients interact with one or more resources, whose state may evolve during the conversation, to achieve their goal. In this talk we present ten conversation patterns we have uncovered within real-world APIs (e.g., Server-side redirection, resource collection traversal, long running request, POST-PUT creation as well as the good old POST once exactly -- and a few others: partial resource editing, basic resource authentication and form-based authentication). We will discuss how the RESTful conversation patterns we have collected can help API designers deal with recurring problems that can only be solved when clients perform more than one basic HTTP interaction with their API.</td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top"><ul><li><a href="http://restalk-patterns.org">http://restalk-patterns.org</a></li><li>Cesare Pautasso, Ana Ivanchikj, Silvia Schreier, A Pattern Language for RESTful Conversations, EuroPloP 2016 (to appear)</li>
<li>Ana Ivanchikj, Cesare Pautasso, and Silvia Schreier. Visual Modeling of RESTful Conversations with RESTalk: an Exploratory Survey. Journal of Software and Systems Modeling May 2016. <a href="http://dx.doi.org/10.1007/s10270-016-0532-2">doi</a></li>
<li>Florian Haupt, Frank Leymann, and Cesare Pautasso, A conversation based approach for modeling REST APIs, 12th Working IEEE / IFIP Conference on Software Architecture (WICSA 2015), Montreal, Canada, May, 2015.</li></ul>
</td>
  </tr>
<!--  <tr>
    <th valign="top">Slides</th>
    <td valign="top"></td>
  </tr> -->
</table>





<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left"><a name="tcc">A RESTful Conversation for Distributed Atomic Transactions</a></th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top">15 Minutes</td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">
The REST architectural style supports the reliable interaction of clients with a single server. However, no guarantees can be made for more complex interactions which require to atomically transfer state among resources distributed across multiple servers. In this paper we describe a lightweight design for transactional composition of RESTful services. The approach -- based on the Try-Cancel/Confirm (TCC) pattern -- does not require any extension to the HTTP protocol. The design assumes that resources are designed to comply with the TCC pattern and ensures that the resources involved in the transaction are not aware of it. It delegates the responsability of achieving the atomicity of the transaction to a coordinator which exposes a RESTful API.</td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top"><ul><li>Guy Pardon, and Cesare Pautasso, <a href="http://design.inf.usi.ch/publications/2014/wsrest/tcc">Atomic Distributed Transactions: a RESTful Design</a>, 5th International Workshop on Web APIs and RESTful Design, Seoul, Korea, ACM, April, 2014.</li></ul>
</td>
  </tr>
<!--  <tr>
    <th valign="top">Slides</th>
    <td valign="top"></td>
  </tr> -->
</table>

