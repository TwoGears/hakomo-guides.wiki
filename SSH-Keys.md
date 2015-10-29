# Misc
##### Copy ssh key
`cat ~/.ssh/id_rsa.pub | pbcopy`

##### Create ssh key
`ssh-keygen -t rsa`

# Heroku
##### Add key to heroku
`heroku keys:add` then `n` then choose key

# Bitbucket
##### Add key to bitbucket
1. copy your *.pub key through the command above (amazon's was a cer i think)
1. Go to your Profile->Manage Account->SSH Keys->Add key and paste the copied key