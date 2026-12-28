zscanfd CAN Interface
=====================

Interface for ZSCANFD devices from `Zilogic`_ for Windows


Installation
-------------------
Refer the user manual from the product page for installation.

Example
-------------------


.. code-block:: python

  import can

  bitrate = 500000
  dbitrate = 4000000

  if __name__ == "__main__":

    can0 = can.interface.Bus(interface="zscanfd", channel=0,
                                bitrate=bitrate, data_bitrate=dbitrate,
                                fd=True, receive_own_messages=False,
                                dev_ser_num="",
                            )

    can1 = can.interface.Bus(interface="zscanfd", channel=1,
                                bitrate=bitrate, data_bitrate=dbitrate, 
                                fd=True, receive_own_messages=False,
                                dev_ser_num="",
                            )

    msg = can.Message(arbitration_id=0x124,
                        data=[1,2,3,4,5,6,7,8,9,10],
                        is_fd=True, bitrate_switch=True,
                        is_extended_id=False,
                      )
    can0.send(msg) 

    recv_can1 = can1.recv(0.1)  
    if recv_can1 is None:
        print('Timeout occurred, no message.')
    else:
        print(recv_can1)
    
    can0.shutdown()
    can1.shutdown()

Interface Creation
---------------------

An interface can be created by passing the device's unique serial number as a string argument (dev_ser_num).
This approach allows multiple ZSCANFD devices to be accessed within a single system.

.. code-block:: python

    can0 = can.interface.Bus(interface="zscanfd", channel=0,
                                bitrate=bitrate, data_bitrate=dbitrate,
                                fd=True, receive_own_messages=False,
                                dev_ser_num="12345678910",
                            )

The interface can also be created without specifying the device's serial number.
This approach allows access to only one ZSCANFD device at a time within a system.

.. code-block:: python

    can0 = can.interface.Bus(interface="zscanfd", channel=0,
                                bitrate=bitrate, data_bitrate=dbitrate,
                                fd=True, receive_own_messages=False,
                            )

.. autoclass:: can.interfaces.zscanfd.ZSCanFdBus
    :show-inheritance:
    :members:


.. _Zilogic: https://zilogic.com/zs1311-usb-can-fd-adapter.html
