实现一个自定义Timeline需要四部分组成：  
Clip（片段资源）：作为轨道中的片段    
Behaviour（行为）：控制片段的行为  
MixerBehaviour（混合器）：混合控制轨道上各片段的行为  
Track（轨道资源）  
所以要完成自定义Timeline需要Playables API的基础。  
  
一.事件触发Timeline    
<img width="551" height="52" alt="image" src="https://github.com/user-attachments/assets/ef68bc3f-f805-40ee-a66b-66ed50819a0b" />    
EventTimeLineBehaviour  
该Timeline主要作用为进入和离开该轨道的片段时触发事件，继承PlayableBehaviour类  
重写ProcessFrame，来进行每帧事件检测    
<img width="739" height="278" alt="image" src="https://github.com/user-attachments/assets/98c2680a-b0a1-45f1-8beb-8b8e2c5cc20a" />  
<img width="637" height="508" alt="image" src="https://github.com/user-attachments/assets/8522e49e-c552-4add-8af6-563f4cf87471" />  
SetContent方法用于初始化行为  
<img width="935" height="365" alt="image" src="https://github.com/user-attachments/assets/6f3c1c57-5173-409f-94fa-66137fcb319d" />  
EventTimeLineClip  
继承PlayableAsset类, 实现ITimelineClipAsset接口，必须重新CreatePlayable方法  
<img width="694" height="390" alt="image" src="https://github.com/user-attachments/assets/3acc0931-e915-439f-ad0f-5fb672461d12" />  
并在创建片段时创建其对应的Behaviour。  
EventTimeLineMixerBehaviour  
混合器同意继承PlayableBehaviour类，重写OnBehaviourPlay来实现对Behaviour的管理  
<img width="788" height="584" alt="image" src="https://github.com/user-attachments/assets/1ccb343b-1566-41eb-9f54-6a0f86e5c2a5" />  
EventTimeLineTrack  
轨道继承TrackAsset类，重写CreateTrackMixer方法来获取并处理混合器  
<img width="816" height="497" alt="image" src="https://github.com/user-attachments/assets/082fe7de-2eef-4f51-907a-0d6269e89f4c" />  
可以看到有一个IEventTimeLineHandler接口，它是用来具体处理进入和离开事件的接口，需要使用事件触发Timeline的类实现接口即可。  
  
  
二.跳过Timeline  
实现ISkipTimeLineHandler接口来返回是否需要跳过该片段  
<img width="489" height="114" alt="image" src="https://github.com/user-attachments/assets/76640437-5ac7-4625-8977-8dc0f5e88295" />  
在混合器中重写ProcessFrame管理整个轨道事件将接口的结果赋值给Behaviour  
<img width="762" height="613" alt="image" src="https://github.com/user-attachments/assets/50da31ce-8cb1-48e9-9eeb-a4720358603f" />  
Behaviour实现跳过的核心API  
<img width="223" height="51" alt="image" src="https://github.com/user-attachments/assets/4df2dde5-576a-442f-b06c-e63d1310a82f" />  

  
三.选择Timeline  
<img width="811" height="108" alt="image" src="https://github.com/user-attachments/assets/810294c4-0e97-4d7f-9f13-0c2bbc54c510" />  
作用为选择其上方的几个轨道，选中的轨道播放，未选中的轨道不播放，选择的轨道采用与选择轨道的相对索引来确定      
<img width="501" height="331" alt="image" src="https://github.com/user-attachments/assets/eaddbf86-6378-4676-a3f2-e802aa42c5d2" />  
为了绕过Timeline自身的限制，单独有一个SelectTimeLineSystem来管理选择轨道  
使用类需继承ISelectTimeLineHandler接口，如下图所示使用  
<img width="623" height="503" alt="image" src="https://github.com/user-attachments/assets/78fa1eb4-ab92-4e4f-bded-4f1ee64b5d39" />  









