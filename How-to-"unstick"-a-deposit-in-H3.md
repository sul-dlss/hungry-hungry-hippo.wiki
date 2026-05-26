Sometimes a deposit can show as still "depositing" in H3 even though it was successfully accessioned into SDR.  This can happen if some kind of problem occurred that is specific to H3 preventing it from updating the state of the work in the H3 database even though the object made it to SDR successfully.  When this happens, the deposit cannot be edited or viewed in H3, since you will get the spinner telling you to wait. However, if you can verify via Argo and PURL that the object was indeed successfully deposited, you can manually reset the state of the deposit in the H3 database to unstick it.

Do this on the H3 rails console:

```
w=Work.find_by(druid:'druid:oo123aa3456') # substitute actual druid here
w.deposit_state # check the current state
=> 'deposit_registering_or_updating' # you should see something like this

w.update(deposit_state:'deposit_not_in_progress') # puts it back into the state where it can be edited again
=> true # if you get false, it didn't save for some reason
```

Be sure you have the correct druid to avoid touching the wrong object.  The H3 UI should update pretty quickly and the spinner should go away.