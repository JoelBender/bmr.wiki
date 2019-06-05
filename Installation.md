## Installation

There is a `Pipfile` in the project for easy installation into a
[Pipenv](https://docs.pipenv.org/en/latest/) Python 3.6 environment:

    $ pipenv install

But it is just as easy to install `bacpypes`, `netifaces` and the
[Eclipse Paho](https://www.eclipse.org/paho/) MQTT library using `pip`:

    $ python -m pip install bacpypes
    $ python -m pip install netifaces
    $ python -m pip install paho-mqtt

The version of **BACpypes-MQTT** compatible with this set of applications is
included in the repository because the BVLL headers and other attributes are
eventually going to be synchronized with **BACnet/SC** which uses Websockets.

## Sites and a Broker

This set of applications assumes there are two or more "sites"; BACnet intranets
that are to be joined together.  The BACnet networking topology and device
identifiers of the two sites should be collected together to plan how the
sites will have new BACnet networks and devices added to them.

It is assumed that _none_ of the sites will have publicly accessible BACnet
communications ports open.

The sites will communicate via an MQTT broker that is accessible to all of them,
and if the broker is on a public Internet service provider, it is extremely
important to secure all of traffic between the BMR and the broker with _at least_
TLS 1.3 secure connections and usernames and passwords.  Setting up and
administering a MQTT broker is not in the scope of this project.