Original method of fixing skates with model replacement mod relied on user manually changing skate's rotation after they were attached to the model. With CharacterAPI I decided not go that way and instead explain how BRC (at least to my knowledge) implements its models.

If you import any of the characters' models into blender, you will notice that all bones are at strange angles.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/84079916-6cab-4a58-bcb7-53fa0edf2b19)

I don't know why they did it this way, it might be because of them using different middleware tools or just being insane. In any case, what interests us are bones for feet, footl and footr. If you enable axes for bones in blender

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/99215aec-e6da-49c9-82a4-ef46d0636506)

we will be able to see axis for each bone

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/abe25011-f5a8-41fd-9dcd-9dd2c7538f82)

and our job will be is to adjust footl and footr bones on our model to match them with game's models. 

Let's take another model as example of how to fix it. I will use Gum's model from JSR (which I sadly wasn't able to get into the game due to some issue with model's shader\shading\model itself that I am not familiar with).

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/d1fc5b1b-d7f1-4127-a571-68d59f9c7a0a)

If we look at her feet bones we can see that they do not match at all to what game's models have.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/68159393-3572-417b-a41f-96327081d87c)

And now we will be fixing it. Start by making both bones parallel to X axis.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/58b90d42-721a-4af6-9e28-22ec7ffb55fd)

Then by adjusting roll property of both bones you should be able to closely match what we see on game's model. For both JSR models that I have 28 degrees did the trick.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/0874ae95-4801-4245-ba6f-cbf83f2664c6)

After that we need to export model to Unity. Export it to fbx with following settings (so you wouldn't get errors related to outline)

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/c7d79191-cad3-4466-b315-2682f19a5e90)

After exporting to fbx and importing our model in Unity we need to make sure that our Avatar is setup correctly. If you are familiar with other model making tutorial you know what to do for the most part, you need to create a humanoid avatar for your model, enable Read\Write and maybe play with the Scale Factor if you still get issue with outlines or other objects, like bikes. I won't go into detail about that and will focus on setting up the avatar. Create Humanoid avatar in Unity for your imported fbx.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/f272cf89-fc36-4950-a4ba-b94de881dca4)

Click Apply and then click Configure, you will notice that the model has twisted ankles (don't mind the twisted spine bone, I had to move it for reasons).

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/216306ed-d5bf-412f-9e36-e3c6ef016128)

In order to fix that grab each bone and use rotate tool to straighten them.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/1b3f2353-ecac-470d-b6f1-f7872628e40c)

Once bones are fixed click Apply on the right side, below bone structure (you might have to scroll down). Leave avatar configuration and test your model with animation tester that you can find in example plugin (that I stole from other tutorial). Attach it to your model as controller.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/232e2935-0a38-4edd-9a5c-4e29a7540ef7)

Now you can click play, if your model dances (assuming your other bones are correctly assigned) and anckles are not twisted in the process then success, you fixed the model without having to readjust skates via code.

Another way you can try testing it is by grabbing skate model from the game and attaching it directly in unity to your feet bone.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/3fc2e12d-6b9a-4c63-b4ad-a0b24730d748)

If you set both position and rotation to 0s, then skate will match the position it will take in game. In this example you can see that left skate is too low to be attached to character's boot, that means we need to raise feetl higher in blender and re-export\import the model, recreating Avatar again, fixing ankles, etc. I recommend deleting fbx each time since Unity has trouble readjusting Avatars once you replace fbx.