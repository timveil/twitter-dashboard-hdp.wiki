# Twitter Dashboard for HDP

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce non urna ex. Sed volutpat mi non dignissim vestibulum. Nunc mattis lectus eros, ut sodales ex ornare eget. Aenean ante eros, suscipit in nulla a, feugiat commodo quam. Aenean non sapien quis nisl rutrum cursus id at nibh. Etiam in porta dui, vel scelerisque velit. Nullam hendrerit libero quis pulvinar varius. Cras felis risus, pretium in enim vitae, consequat efficitur risus. Curabitur laoreet risus nisl, nec faucibus urna gravida nec. Curabitur viverra et sapien eu bibendum. Donec ac consequat metus. Maecenas at dolor leo. Nulla vel diam aliquet eros tempus sagittis sed eu lectus.


## Getting Started

A couple things to consider before getting started

1. I'm using a Mac
1. Among other wonderful tools, I have Java, Maven, Git, VirtualBox and IntelliJ installed on my Mac
1. You'll need a [Twitter Developer Account](https://dev.twitter.com/)
1. This looks long and complicated but it's really pretty simple

## Prepare Your Mac

1. Download and install the [Hortonworks Sandbox] (http://hortonworks.com/products/hortonworks-sandbox/#install)
1. Give your Sandbox instance `8192` MB of RAM and `4` CPUs
1. Update your `/etc/hosts` file to point `127.0.0.1` to `sandbox.hortonworks.com`
1. Update Port Forwarding on your Sandbox Network Adapter.  This is done via Virtual Box > Settings.  Add the following ports:
  * `9092` (storm)
  * `8005` (storm)
  * `8983` (solr)
1. Start the Sandbox from VirtualBox instance

## Choose Your Flavor
1. [[Install Instructions for HDP 2.1|HDP2.1]]
1. [[Install Instructions for HDP 2.2|HDP2.2]]