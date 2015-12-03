<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [Sequences](#T-Nyan-Modules-Web-REST-Sequences 'Nyan.Modules.Web.REST.Sequences')
  - [End()](#M-Nyan-Modules-Web-REST-Sequences-End 'Nyan.Modules.Web.REST.Sequences.End')
  - [Start()](#M-Nyan-Modules-Web-REST-Sequences-Start 'Nyan.Modules.Web.REST.Sequences.Start')

<a name='assembly'></a>
# Nyan.Modules.Web.REST [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Nyan-Modules-Web-REST-Sequences'></a>
## Sequences [#](#T-Nyan-Modules-Web-REST-Sequences 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Modules.Web.REST

##### Summary

Initialization hooks for the REST module.

<a name='M-Nyan-Modules-Web-REST-Sequences-End'></a>
### End() `method` [#](#M-Nyan-Modules-Web-REST-Sequences-End 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Shutdown sequence hook for the rest module. Intercepts and logs the reason, and call the core shutdown sequence.

##### Parameters

This method has no parameters.

<a name='M-Nyan-Modules-Web-REST-Sequences-Start'></a>
### Start() `method` [#](#M-Nyan-Modules-Web-REST-Sequences-Start 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Start-up sequence hook for the rest module. Register and initializes WebApi routes.

##### Parameters

This method has no parameters.
