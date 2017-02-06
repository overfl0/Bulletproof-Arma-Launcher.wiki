# Create your own Launcher
* [[Set up your environment|Set-up-your-environment]]
   * [[Get the Virtual Machine|Set-up-your-environment#get-the-virtual-machine]]
   * [Create a directory for your launcher resources](Set-up-your-environment#create-a-directory-for-your-launcher-resources)
   * [Select your launcher as the current one](Set-up-your-environment#select-your-launcher-as-the-current-one)
   * [Configure the launcher](Set-up-your-environment#configure-the-launcher)
   * [Note on reusing assets from TacBF or Frontline](Set-up-your-environment#note-on-reusing-assets-from-tacbf-or-frontline)

* [[Running and making changes to the launcher|Running-and-making-changes-to-the-launcher]]
   * [Run the launcher](Running-and-making-changes-to-the-launcher#run-the-launcher)
   * [devmode.conf](Running-and-making-changes-to-the-launcher#devmodeconf)
   * [Changes required to run the launcher in the VM](Running-and-making-changes-to-the-launcher#changes-required-to-run-the-launcher-in-the-vm)
         * [arma_path (devmode.conf)](Running-and-making-changes-to-the-launcher#arma_path-devmodeconf)
         * [steam_executable (devmode.conf)](Running-and-making-changes-to-the-launcher#steam_executable-devmodeconf)
         * [ts_* (devmode.conf)](Running-and-making-changes-to-the-launcher#ts_-devmodeconf)
   * [Installing real Teamspeak](Running-and-making-changes-to-the-launcher#installing-real-teamspeak)
   * [Making changes to the launcher python code](Running-and-making-changes-to-the-launcher#making-changes-to-the-launcher-python-code)
* [[Mod management|Mod-management]]
   * [File structure on the server](Mod-management#file-structure-on-the-server)
   * [Launcher modus operandi](Mod-management#launcher-modus-operandi)
   * [metadata.json](Mod-management#metadatajson)
      * [Explanation of the values](Mod-management#explanation-of-the-values)
   * [Creating and updating mods](Mod-management#creating-and-updating-mods)
      * [Creating a new metadata.json](Mod-management#creating-a-new-metadatajson)
      * [Adding new servers and modifying current servers](Mod-management#adding-new-servers-and-modifying-current-servers)
      * [Adding new mods](Mod-management#adding-new-mods)
      * [Updating mods](Mod-management#updating-mods)
         * [Preparing for the mod update](Mod-management#preparing-for-the-mod-update)
         * [The update](Mod-management#the-update)
