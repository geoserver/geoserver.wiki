This page assumes you want to ask for a bug fix, improvement or new feature in GeoServer (or GeoTools, GeoWebCache, JAI-EXT or ImageIO-EXT), describes what expectations you should have, and how to proceed for its successful integration into the code base.

## Asking for a fix/feature/improvement

When considering a new feature or an improvement to an existing functionality there are two critical items to consider:

* Making sure the request is accepted by the community in terms of the functionality it provides, its interaction with the existing functional bits, any protocol or GUI changes, and internal development

* Putting enough developer resources behind the idea to make it happen

Bug fixing-wise, normally only the second item applies, even though sometimes what looks like a bug to some is an intended feature for others, so a bit of discussion never hurts.

### Discussion

Get on a forum or mailing list and discuss the change, providing as much context as possible, and be open to others chiming in and providing improvements, perspectives on how it interacts with the other bits, and so on. 

Which forum or mailing list works best depends on your background:

* If you are a developer and will implement the change, probably go directly to the developer list/forum
  
  - [GeoServer Developer Forum](https://discourse.osgeo.org/c/geoserver/developer/63),
  - [geotools-devel](https://lists.sourceforge.net/lists/listinfo/geotools-devel)

* If you are not going to develop the change yourself, best to stick on the users mailing list/forum instead
  
  - [GeoServer User Forum](https://discourse.osgeo.org/c/geoserver/user/51)
  - [geotools-gt2-users](https://lists.sourceforge.net/lists/listinfo/geotools-gt2-users)

### Resourcing

Most GeoServer development is funded by commercial companies, which give their work back to the project. That work follows what their customers pay for: as Paul Ramsey once put it, in open source "everyone is getting what everybody else paid for". The rest is done by contributors in their spare time, and like anyone else at the weekend, they choose what they want to work on.

So finding development resources is up to you and the other people interested in the fix/improvement/feature.
Sharing an idea or a problem, hoping that someone will implement/solve it, for free, within a deadline that is useful to you, usually ends in disappointment.

For this reason, please do not open "feature request" and "improvement" tickets unless the idea has been discussed and resourced beforehand. Tickets of this kind are closed after one year of inactivity.
Bug reports are welcome and stay in the issue tracker indefinitely. Be aware that there is no expected date for a fix: a bug gets fixed when someone has the time, or the funding, to work on it.

The two main forms of "resources" are time and money, your own or shared with other users.

If you can neither develop nor fully fund the change yourself, discuss it in public anyway. You might find that the same result can be achieved by simpler or existing means, or by a change that is easier to code or fund. You might also find other users who need the same thing and are willing to share the cost. Money can be donated to GeoServer through OSGeo, with a note saying what it should be used for: you can organize funding collection for an activity you care for.

Pooled money only helps if it turns into a concrete plan. Before collecting funds, get a quote from a developer or a support provider, agree on the scope, and make sure the total covers the full cost. The 
project will not organize this for you: someone interested in the change has to drive it, and shared funding succeeds when one person takes on that role.


If instead you have no developer skills but can fund the new feature on your own, you can go directly to the [commercial support providers](https://geoserver.org/support/) and ask for a quote: in case of successful negotiation they can help you develop the idea, discuss it with the community, and get it implemented for a fixed deadline.

In case you cannot develop nor fully fund the change yourself, it's still a good idea to discuss the feature in public: you might discover the same result can be achieved by simpler/existing means, by an easier to code/fund modification, or find other users willing to fund the development together.

## Contribution administrivia

Depending on the size and type of contribution different levels of discussion might be needed.

For fixes, small improvements, and isolated new features, you can normally just get away with a forum discussion, making sure people are happy with the direction things are going, and in particular, in case of changes to a single module, it's important to make sure the module maintainer is ok with it.

A feature could be its own plugin module. In that case, you can ask to create a [community module](https://docs.geoserver.org/main/en/developer/policies/community-modules/) and code your way in without much red tape (you will be the maintainer of that module). A community module can later become an official extension once it meets the requirements for it.

For large changes involving core modules, and anything that has backward compatibility implications, a formal [proposal](https://github.com/geoserver/geoserver/wiki/Proposals) will need to be written, discussed, and finally voted by the Project Steering Committee (GeoTools has a similar [mechanism](https://github.com/geotools/geotools/wiki/Proposals)).

## Coding it

In case you are coding the new feature/improvement make sure you are following the coding guidelines, testing, and contribution agreement requirements as detailed in the [contribution guide](https://github.com/geoserver/geoserver/blob/master/CONTRIBUTING.md).
In case of doubt, ask on the developer forum for directions.