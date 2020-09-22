HACS is the Home Assistant Community Store. 

To download, this assumes you already have the samba addon installed.

Download the latest hacs.zip from here: https://github.com/hacs/integration/releases

in the Samba share create filepath `config/custom_components/hacs` and extract the contents of hacs.zip into this folder.

Restart your Home Assistant instance from the web browser Configuration>Server Controls>Restart

Create a github token named HACS at https://github.com/settings/tokens

copy the token

Go back to your Home Assistant Dashboard to Configuration>Integrations and add new HACS

Once installed, copy your token

you may need to restart it again before you can access your HACS integrations



