### CANCELED:iptables work has been canceled in favor of [more sustainable solutions](https://github.com/OpenInternet/co-pilot/issues/30)

#### Co-Pilot to Netfilter Translation: 

NOTE: when a term is defined using the co-pilot [glossary](https://github.com/OpenInternet/co-pilot/wiki/Glossary) it is italicized below.If it is a netfilter/iptables usage of the term it will not be italicized.

All Co-Pilot rules with the same *Target* will be contained in a netfilter [user defined chain.](http://www.netfilter.org/documentation/HOWTO//packet-filtering-HOWTO-7.html#ss7.4) When a packet matches a [rule](http://www.netfilter.org/documentation/HOWTO//packet-filtering-HOWTO-7.html#ss7.2) whose *target* is a user-defined chain, the packet begins traversing the rules in that user-defined chain.

![All possible IP tables paths](https://raw.github.com/wiki/openinternet/co-pilot/images/all_possible_iptables_paths.png)

If a chain doesn't decide the fate of the packet, then once traversal on that chain has finished, traversal resumes on the next rule in the current chain. This means that the first rule that blocks, discards, or forwards a packet on will be carried out without concern for any later rules. The Co-pilot interface must make sure that the interface provides a logical way to prevent incompatible rule sets that may cause inconsistent behavior. 


### Using Ip-Tables

#### Adding and Removing Rules and Profiles

iptables-save and iptables-restore are used to save and restore rule-sets to a specific ip-tables file-format. One reason for using the iptables-save and iptables-restore commands is that they speed up the loading and saving of larger rule-sets considerably. As co-pilot rule sets grow in size to [accommodate regional censoship profiles](https://github.com/OpenInternet/co-pilot/issues/10) using these code bases as the saving and loading mechanisms will become more and more important.

#### URL based blocking

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/url_block_basic.png)

#### DNS based blocking (with blockpages)

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/blockpages.png)

#### HTTPS based blocking

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/http_block_basic.png)

#### DNS redirection

#### Application based blocking



