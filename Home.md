Welcome to the UnityInputTransfer wiki! This is just a simple guideline to get you started! Might update to a more thorough tutorial later!

First of all, instead of downloading the project, it might be better to create a new one, preferable using Unity 2021.3 LTS (due to 2022 having minor issues with the Editor).

Make sure to install the [Input System](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Installation.html) from the Package Manager. You can either download [Mirror](https://mirror-networking.com) or copy the version this project provides. Lastly, make sure to copy the Barebones and Input System Framework folders to your Assets folder.

The framework comes with a pre-made Input Action Asset.
![Screenshot_13](https://github.com/HeftyCoder/UnityInputTransfer/assets/135903670/a1d1150f-bf53-463b-87c8-2fd0f5ee32b1)

# Test Scenes

There are also two example scenes, one for playing inside the Unity Editor or a build, called Test Server Scene and one for building on a smartphone, called Test Client Scene. 

Check the DeviceServerInputControl component in the Device Server prefab. You can add Unity events there. You can also add events in code as indicated by the MoveController.cs script. If you change the map you'll need to hit the Self Initialize on the DeviceServerInputControl's Context menu. If you do that, you'll lose all the events you have manually connected. This might be resolved in later versions.
![Screenshot_19](https://github.com/HeftyCoder/UnityInputTransfer/assets/135903670/de886d4a-148a-4cde-8a5a-6181238af7b9)

For the Phone scene, it's set up so you'll connect with your PC with your IP in the local network and port 5000. Once you build it for the phone and connect, you should be able to move one of the Cubes with the virtual joysticks and control the other Cube's rotation. Also, notice how you can connect more than one devices in the DeviceClient menu. If the dropdowns aren't working correctly, it's because you're in Unity 2022. Check the various controller examples in the Controllers folder to make your own or modify them however you like! 
![Screenshot_17](https://github.com/HeftyCoder/UnityInputTransfer/assets/135903670/319d9215-2958-4a29-8463-1a24adcaa4c4)


# About the PhonePosition and PhoneRotation

These are made to work when your phone is an AR controller. You'd have to make a new controller that reads from those inputs and pass it to the DeviceServerInputEvents. Also, you'd have to assign the AR Camera transform to the Tracked Motion field in the Device Client. If you simply want to get the rotation of the phone, it's better to use the Attitude sensor which has already been assigned.
