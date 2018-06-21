The Ties.DB protocol should be compact yet extensible. That is why we have chosen [EBML](http://matroska-org.github.io/) as the base message format.

Ties.DB protocol is used to manipulate data. Data definition is done onchain. See [[Creating tablespaces and tables]].

There are several types of messages:

* [[ModificationRequest]] - request to modify rows
* [[ModificationResponse]] - response to modification request
* [[RecollectionRequest]] - request to recollect (select) rows
* [[RecollectionResponse]] - response to recollection request
* [[Error]] - response in case of fatal error