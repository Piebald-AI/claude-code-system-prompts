<!--
name: "Data: SDK context usage autoWindowAnnouncement field"
description: "Documents the one-time host announcement and choices for a lower auto-compact window."
ccVersion: "2.1.350"
-->
@internal The one-time announcement that 'auto' is a lower window, for a host to show. Present where the account is owed it and its choices can hold: send '/autocompact auto all', '/autocompact auto model' (this model only), '/autocompact keep all', or, where the person closes it, '/autocompact not now'. With hasSavedSize, the first two replace sizes that the person saved. In a cloud session the host remembers who was asked. loweredModels names the models that 'auto all' puts on auto, and keptFullModels those that 'keep all' leaves at 1M. keptSizes gives, by model, the sizes to save to the account for the models that an answer does not put on auto.
