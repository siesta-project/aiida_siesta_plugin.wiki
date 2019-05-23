## NOTE about the MIGRATION to AiiDA-1.0

Please check out the `workflow-migration` branch to get the latest code. The migration is basically complete for the
Siesta plugin itself. In addition, the `base` workflow works, but it is in need of refactoring.

Working examples in aiida_siesta/examples:

   * plugins/siesta/test_siesta.py
   * workflows/test_base_wk.py

For the workflow example you need to upload a pseudopotential family.
