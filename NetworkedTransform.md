![](https://i.imgur.com/m9iGuS9.png)
The NetworkedTransform is a "prototype component" included in the MLAPI. It's a component that was designed to be used for prototyping but can probably be used more extensively than that far into development and even into production.

#### Configuration

* SendsPerSecond
_This indicates the number of times per second that a position update will be sent._
* AssumeSyncedSends
_Should be true if the SendsPerSecond is guaranteed to be the same on the sender and receiver. This helps with interpolation._
* InterpolatePosition
_If set to true, the receiver of the message will interpolate the position received._
* Snap Distance
_If a position update receives is further than this amount away from the last position. The transform will be teleported rather than interpolated as this is assumed to be a large move._
* Interpolate server
_Defines if interpolation should be applied to the server_
* Min meters
_The minimum amount of units the transform has to be moved for a new sync to be sent_
* Min degrees
_The minimum amount of degrees the transform has to be rotated for a new sync to be sent_
* Enable proximity
_If true, position updates will only be sent to the clients whose PlayerObject are within the ProxmityRange_
* Proximity range
_The range in units_