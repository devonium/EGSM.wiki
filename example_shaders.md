- [Sobel operator(PP)](#sobel-operator-postprocess)
- [Sobel operator(PE)](#sobel-operator-per-object)
- [Basic lightning + lack of vertex position precision (PE)](#basic-lightning--lack-of-vertex-position-precision-per-object)
- [Shader override (PE)](#shader-override)
- [How to use WorldPosDepthBuffer (PP)](#how-to-use-worldposdepthbuffer-postprocess)

Sobel operator (PostProcess)
---
![](https://i.imgur.com/T5dU9xx.jpeg)
vmt
```
SobelOperator
{
	"$basetexture"			"_rt_fullframefb"
	"$SBColor" "{255 0 0}"
}
```
lua
```lua
if !EGSM or !(EGSM.Version > 0) then return end -- DON'T FORGET TO CHECK
local function CompileShaders()
shaderlib.CompileVertexShader("SobelOperatorVertexShader", 0, [==[
```
```H
#include "common_vs_fxc.h"

struct VS_INPUT
{
	float4 vPos					: POSITION;
};

struct VS_OUTPUT
{
	float4 projPosSetup	: POSITION;
};

VS_OUTPUT main( const VS_INPUT v )
{
	VS_OUTPUT o = (VS_OUTPUT)0;

	float4 vProjPos = mul(  v.vPos, cViewProj );
	vProjPos.z = dot( v.vPos, cViewProjZ );
  	o.projPosSetup = vProjPos;
	return o;
}
```
```lua
]==])

shaderlib.CompilePixelShader("SobelOperatorPixelShader", 0, [==[
```
```H
sampler FrameBuffer : register(s0);
float3  SBColor : register(c0);

struct PS_IN
{
	float2 P 			: VPOS;
};

float4 main(PS_IN i ) : COLOR
{
	float4 edge_x = float4(0,0,0,0);
	float4 edge_y = float4(0,0,0,0);

	for (int dx = -1; dx <= 1; dx++)
    {
        for (int dy = -1; dy <= 1; dy++)
        {
            float2 uv = (i.P + float2(dx,dy)) / SCR_S;

            float4 pixel = tex2D(FrameBuffer, uv);

            edge_x += float(dx + dx * abs(dy)) * pixel;
            edge_y += float(dy + dy * abs(dx)) * pixel;
        }
    }

	float edge_x_max = max(edge_x.r, max(edge_x.g, edge_x.b));
    float edge_y_max = max(edge_y.r, max(edge_y.g, edge_y.b));

	float edge = edge_x_max * edge_x_max + edge_y_max * edge_y_max;

	float4 color = float4(0, 0, 0, 1);

	if(edge < 25)
	{
		color = float4((SBColor * edge), 1);
	}

	return color;
};
```
```lua
]==])

end
CompileShaders()

local shader = shaderlib.NewShader("SobelOperator")

shader:SetPixelShader("SobelOperatorPixelShader")
shader:SetVertexShader("SobelOperatorVertexShader")

shader:BindTexture(0, PARAM_BASETEXTURE)

local SBColor = shader:AddParam("$SBColor", SHADER_PARAM_TYPE_COLOR)
shader:SetPixelShaderConstantFP(0, SBColor)

local mat = Material("example_model_material")
local screentexture = render.GetScreenEffectTexture()

hook.Add("RenderScreenspaceEffects", "SobelOperator", function()
	render.UpdateScreenEffectTexture()
	render.CopyRenderTargetToTexture(screentexture)
	render.SetMaterial(mat)
	render.DrawScreenQuad()
end )

hook.Add("RecompileShaders", shader:GetName(), CompileShaders)
```

Sobel operator (Per-object)
---
![](https://i.imgur.com/hZtra5j.png)
vmt
```
SobelOperator
{
	"$basetexture"			"_rt_fullframefb"
	"$SBColor" "{255 0 0}"
}
```
lua
```lua
if !EGSM or !(EGSM.Version > 0) then return end -- DON'T FORGET TO CHECK
local function  CompileShaders()
shaderlib.CompileVertexShader("SobelOperatorVertexShader", 0, [==[
```
```H
#include "common_vs_fxc.h"
float curtime : register(c48);

struct VS_INPUT
{
	float4 vPos					: POSITION;		// Position
	float4 vNormal				: NORMAL;		// Normal
	float4 vBoneWeights			: BLENDWEIGHT;	// Skin weights
	float4 vBoneIndices			: BLENDINDICES;	// Skin indices
};

struct VS_OUTPUT
{
	float4 projPosSetup	: POSITION;
};

VS_OUTPUT main( const VS_INPUT v )
{
	VS_OUTPUT o = (VS_OUTPUT)0;

	float3 vNormal;
	DecompressVertex_Normal( v.vNormal, vNormal );

	float3 worldNormal, worldPos;
	SkinPositionAndNormal( SKINNING, v.vPos, vNormal, v.vBoneWeights, v.vBoneIndices, worldPos, worldNormal );

	float4 vProjPos = mul( float4( worldPos, 1 ), cViewProj );
	vProjPos.z = dot( float4( worldPos, 1  ), cViewProjZ );
  	o.projPosSetup = vProjPos;

	return o;
}
```
```lua
]==])

shaderlib.CompilePixelShader("SobelOperatorPixelShader", 0, [==[
```
```H
sampler FrameBuffer : register(s0);
float3  SBColor : register(c0);

struct PS_IN
{
	float2 P 			: VPOS;
};

float4 main(PS_IN i ) : COLOR
{
	float4 edge_x = float4(0,0,0,0);
	float4 edge_y = float4(0,0,0,0);

	for (int dx = -1; dx <= 1; dx++)
    {
        for (int dy = -1; dy <= 1; dy++)
        {
            float2 uv = (i.P + float2(dx,dy)) / SCR_S;

            float4 pixel = tex2D(FrameBuffer, uv);

            edge_x += float(dx + dx * abs(dy)) * pixel;
            edge_y += float(dy + dy * abs(dx)) * pixel;
        }
    }

	float edge_x_max = max(edge_x.r, max(edge_x.g, edge_x.b));
    float edge_y_max = max(edge_y.r, max(edge_y.g, edge_y.b));

	float edge = edge_x_max * edge_x_max + edge_y_max * edge_y_max;

	float4 color = float4(0, 0, 0, 1);

	if(edge < 25)
	{
		color = float4(SBColor*edge, 1);
	}

	return color;
};
```
```lua
]==])
end
CompileShaders()

local shader = shaderlib.NewShader("SobelOperator")

shader:SetPixelShader("SobelOperatorPixelShader")
shader:SetVertexShader("SobelOperatorVertexShader")

shader:BindStandardTexture(0, STDTEXTURE_FRAME_BUFFER_FULL_TEXTURE_0)

local SBColor = shader:AddParam("$SBColor", SHADER_PARAM_TYPE_COLOR)
shader:SetPixelShaderConstantFP(0, SBColor)

shader:SetFlags(MATERIAL_VAR_TRANSLUCENT)
shader:SetFlags2(MATERIAL_VAR2_SUPPORTS_HW_SKINNING)

hook.Add("RecompileShaders", shader:GetName(), CompileShaders)
```

Basic lightning + lack of vertex position precision (Per-object)
---

![](https://i.imgur.com/oOq2WEb.jpeg)
vmt
```
BasicLightning
{
	"$basetexture"			"hunter/myplastic"
}
```
lua
```lua
if !EGSM or !(EGSM.Version > 0) then return end -- DON'T FORGET TO CHECK
local function CompileShaders()
shaderlib.CompileVertexShader("VShading1", 0, [==[
```
```H
#include "common_vs_fxc.h"

struct VS_INPUT
{
	float4 vPos			: POSITION;
	float4 vBoneWeights	: BLENDWEIGHT;
	float4 vBoneIndices	: BLENDINDICES;
	float4 vNormal		: NORMAL;
	float2 vTexCoord0	: TEXCOORD0;
};

struct VS_OUTPUT
{
	float4 projPosSetup	: POSITION;
	float2 baseTexCoord	: TEXCOORD0;
	float4 lightAtten	: TEXCOORD1;
	float3 worldNormal	: TEXCOORD2;
	float3 worldPos		: TEXCOORD3;
	float4 projPos		: TEXCOORD4;
};

VS_OUTPUT main( const VS_INPUT v )
{
	VS_OUTPUT o = ( VS_OUTPUT )0;

	float3 vNormal;
	DecompressVertex_Normal( v.vNormal, vNormal );

	float3 worldNormal, worldPos;
	SkinPositionAndNormal( SKINNING, v.vPos, vNormal, v.vBoneWeights, v.vBoneIndices, worldPos, worldNormal );

	worldPos = round(worldPos);

	// Transform into projection space
	float4 vProjPos = mul( float4( worldPos, 1 ), cViewProj );
	o.projPosSetup = vProjPos;
	vProjPos.z = dot( float4( worldPos, 1  ), cViewProjZ );
	o.projPos = vProjPos;

	// Needed for water fog alpha and diffuse lighting
	o.worldPos = worldPos;
	o.worldNormal = normalize( worldNormal );

	// Scalar attenuations for four lights
	o.lightAtten.xyz = float4(0,0,0,0);

	#if ( NUM_LIGHTS > 0 )
		o.lightAtten.x = GetVertexAttenForLight( worldPos, 0, false );
	#endif
	#if ( NUM_LIGHTS > 1 )
		o.lightAtten.y = GetVertexAttenForLight( worldPos, 1, false );
	#endif
	#if ( NUM_LIGHTS > 2 )
		o.lightAtten.z = GetVertexAttenForLight( worldPos, 2, false );
	#endif
	#if ( NUM_LIGHTS > 3 )
		o.lightAtten.w = GetVertexAttenForLight( worldPos, 3, false );
	#endif

	o.baseTexCoord = v.vTexCoord0;
	return o;
}
```
```lua
]==])

shaderlib.CompilePixelShader("PShading1", 0, [==[
```
```H
#include "common_fxc.h"
#include "shader_constant_register_map.h"
#include "common_vertexlitgeneric_dx9.h"
#include "common_flashlight_fxc.h"
sampler BaseTexture : register(s0);

sampler ShadowDepthSampler		: register( s4 );
sampler NormalizeRandRotSampler	: register( s5 );
sampler FlashlightSampler		: register( s6 );

const float4 g_DiffuseModulation			: register( PSREG_DIFFUSE_MODULATION );
const float4 g_ShadowTweaks					: register( PSREG_ENVMAP_TINT__SHADOW_TWEAKS );
const float3 cAmbientCube[6]				: register( PSREG_AMBIENT_CUBE );
const float4 g_EyePos						: register( PSREG_EYEPOS_SPEC_EXPONENT );
const float4 g_FogParams					: register( PSREG_FOG_PARAMS );
const float4 g_FlashlightAttenuationFactors	: register( PSREG_FLASHLIGHT_ATTENUATION );			// On non-flashlight pass
const float4 g_FlashlightPos_RimBoost		: register( PSREG_FLASHLIGHT_POSITION_RIM_BOOST );
const float4x4 g_FlashlightWorldToTexture	: register( PSREG_FLASHLIGHT_TO_WORLD_TEXTURE );
PixelShaderLightInfo cLightInfo[3]			: register( PSREG_LIGHT_INFO_ARRAY );				// 2 registers each - 6 registers total (4th light spread across w's)

#define g_FlashlightPos					g_FlashlightPos_RimBoost.xyz
const float4 g_ShaderControls				: register( PSREG_SHADER_CONTROLS);

struct PS_INPUT
{
	float3 spos			: VPOS;
	float2 baseTexCoord	: TEXCOORD0;
	float4 lightAtten	: TEXCOORD1;
	float3 worldNormal	: TEXCOORD2;
	float3 worldPos		: TEXCOORD3;
	float4 projPos		: TEXCOORD4;
};

float4 main( PS_INPUT i ) : COLOR
{
	float4 baseColor = tex2D( BaseTexture, i.baseTexCoord);
	float3 diffuseLighting = float3(0,0,0);


#if FLASHLIGHT || X64
        float4 flashlightSpacePosition = mul( float4( i.worldPos, 1.0f ), g_FlashlightWorldToTexture );
	diffuseLighting = DoFlashlight( g_FlashlightPos, i.worldPos, flashlightSpacePosition, i.worldNormal,
	g_FlashlightAttenuationFactors.xyz,
		g_FlashlightAttenuationFactors.w, FlashlightSampler, ShadowDepthSampler,
		FlashlightSampler, 0, false, false, i.spos, false);
#endif

#if !FLASHLIGHT || X64
	// Summation of diffuse illumination from all local lights
	diffuseLighting += PixelShaderDoLighting( i.worldPos, i.worldNormal,
		float3( 0.0f, 0.0f, 0.0f ), false, true, i.lightAtten,
		cAmbientCube, NormalizeRandRotSampler, NUM_LIGHTS, cLightInfo, true,

		// These are dummy parameters:
		false, 1.0f,
		false, BaseTexture );
#endif

	float3 result = baseColor.rgb *  g_DiffuseModulation * diffuseLighting;
	float alpha = baseColor.a * g_DiffuseModulation.a;

	float fogFactor =  CalcPixelFogFactor( g_fPixelFogType, g_FogParams, g_EyePos.z, i.projPos.z, i.projPos.z );
	alpha = lerp( alpha, fogFactor, g_fWriteWaterFogToDestAlpha );
	return FinalOutput( float4( result, alpha ), fogFactor, g_fPixelFogType, TONEMAP_SCALE_LINEAR, g_fWriteDepthToAlpha, i.projPos.z );
}
```
```lua
]==])
end
CompileShaders()

local shader = shaderlib.NewShader("BasicLightning")

shader:SetPixelShader("PShading1")
shader:SetVertexShader("VShading1")

shader:BindTexture(0, PARAM_BASETEXTURE)
shader:EnableFlashlightSupport(true)

shader:SetPixelShaderStandardConstant(PSREG_LIGHT_INFO_ARRAY, STDCONST_LIGHT_INFO)
shader:SetPixelShaderStandardConstant(PSREG_FOG_PARAMS, STDCONST_FOG_PARAMS)
shader:SetPixelShaderStandardConstant(PSREG_DIFFUSE_MODULATION, STDCONST_DIFFUSE_MODULATION)
shader:SetPixelShaderStandardConstant(PSREG_AMBIENT_CUBE, STDCONST_AMBIENT_CUBE)
shader:SetPixelShaderStandardConstant(PSREG_SHADER_CONTROLS, STDCONST_SHADER_CONTROLS)

shader:SetFlags(MATERIAL_VAR_HALFLAMBERT)
shader:SetFlags2(MATERIAL_VAR2_SUPPORTS_HW_SKINNING+MATERIAL_VAR2_LIGHTING_VERTEX_LIT)

hook.Add("RecompileShaders", shader:GetName(), CompileShaders)
```

# Shader override

![](https://i.imgur.com/na5fyJO.jpeg)

```lua
if !EGSM or !(EGSM.Version > 1) then return end -- DON'T FORGET TO CHECK
local function  CompileShaders()
shaderlib.CompileVertexShader("VertexLitGeneric_VertexShader", 0, [==[
```
```H
#include "common_vs_fxc.h"
float curtime : register(c48);

struct VS_INPUT
{
	float4 vPos					: POSITION;		// Position
	float4 vNormal				: NORMAL;		// Normal
	float4 vBoneWeights			: BLENDWEIGHT;	// Skin weights
	float4 vBoneIndices			: BLENDINDICES;	// Skin indices
	float2 vTexCoord0	: TEXCOORD0;
};

struct VS_OUTPUT
{
	float4 projPosSetup	: POSITION;
	float2 vTexCoord0	: TEXCOORD0;
};

VS_OUTPUT main( const VS_INPUT v )
{
	VS_OUTPUT o = (VS_OUTPUT)0;

	float3 vNormal;
	DecompressVertex_Normal( v.vNormal, vNormal );

	float3 worldNormal, worldPos;
	SkinPositionAndNormal( SKINNING, v.vPos, vNormal, v.vBoneWeights, v.vBoneIndices, worldPos, worldNormal );

	float4 vProjPos = mul( float4( worldPos, 1 ), cViewProj );
	vProjPos.z = dot( float4( worldPos, 1  ), cViewProjZ );
  	o.projPosSetup = vProjPos;
	o.vTexCoord0 = v.vTexCoord0;
	return o;
}
```
```lua
]==])

shaderlib.CompilePixelShader("VertexLitGeneric_PixelShader", 0, [==[
```
```H
sampler FrameBuffer : register(s0);
float vel : register(c0);

struct PS_IN
{
	float2 vTexCoord 			: TEXCOORD0;
	float2 pPos					: VPOS;
};

float4 main(PS_IN i ) : COLOR
{
	float4 c = tex2D(FrameBuffer, i.vTexCoord);
	c.rgb = (vel/500+0.1)-c.rgb;
	return c;
};
```
```lua
]==])
end
CompileShaders()

local shader = shaderlib.NewShader("VertexLitGeneric")

shader:SetPixelShader("VertexLitGeneric_PixelShader")
shader:SetVertexShader("VertexLitGeneric_VertexShader")

shader:BindTexture(0, PARAM_BASETEXTURE)
shader:EnableFlashlightSupport(true)

hook.Add("Think", "", function()
	shader:SetPixelShaderConstant(0, LocalPlayer():GetVelocity():Length())
end)

shader:SetFlags(0)
shader:SetFlags2(MATERIAL_VAR2_SUPPORTS_HW_SKINNING+MATERIAL_VAR2_LIGHTING_VERTEX_LIT)

hook.Add("RecompileShaders", shader:GetName(), CompileShaders)
```

How to use WorldPosDepthBuffer (PostProcess)
---
![](https://i.imgur.com/JyQYyvS.png)

vmt
```
WDDemo
{
}  
```
```lua
if !EGSM or !(EGSM.Version >= 5) then return end -- DON'T FORGET TO CHECK
local function  CompileShaders()
shaderlib.CompileVertexShader("WDDemoVSH", 0, [==[
```
```H
#include "common_vs_fxc.h"
struct VS_INPUT
{
	float4 vPos					: POSITION;		// Position
	float4 vTexCoord				: TEXCOORD0;
};

struct VS_OUTPUT
{
	float4 projPosSetup	: POSITION;
	float4 vTexCoord				: TEXCOORD0;
};

VS_OUTPUT main( const VS_INPUT v )
{
	VS_OUTPUT o = (VS_OUTPUT)0;
	float4 vProjPos = mul( v.vPos, cViewProj );
	vProjPos.z = dot(  v.vPos, cViewProjZ );
  	o.projPosSetup = vProjPos;
	o.vTexCoord = v.vTexCoord;
	return o;
}
```
```lua
]==])

shaderlib.CompilePixelShader("WDDemoPSH", 0, [==[
```
```h
sampler WDBuffer : register(s0);

float4 eyepos_curtime : register(c0);

struct PS_IN
{
	float2 vTexCoord				: TEXCOORD0;
};

float4 main(PS_IN i ) : COLOR
{
	float4 wd = tex2D(WDBuffer, i.vTexCoord);
	float3 linear_wpos = 1/wd.xyz;
    float  linear_depth = 1/wd.w;
	
	float dist = distance(linear_wpos.xy, eyepos_curtime.yzw);
	
	float far = 125+abs(cos(eyepos_curtime.x / 5))*1000;
	float near = far-5;
	
	if(dist > near && dist < far)
	{
		float4 c = float4(1,0,0,1);
		c *= (dist-(near-1))/8;
		c.rgb += wd.w * (1-c.a);
		c.a = 1;
		return c;
	}
	
	float4 c = 1;
	c.rgb = wd.w * 55;
	return c;
};
```
```lua
]==])
end
CompileShaders()

local shader = shaderlib.NewShader("WDDemo")
 
shader:SetPixelShader("WDDemoPSH")
shader:SetVertexShader("WDDemoVSH")

shader:SetParamDefValue(PARAM_BASETEXTURE, "_rt_ResolvedFullFrameDepth")
shader:BindTexture(0, PARAM_BASETEXTURE)

shader:SetFlags(MATERIAL_VAR_TRANSLUCENT)

local mat = Material( "testmat" )

hook.Add("RenderScreenspaceEffects", shader:GetName(), function()
	render.SetMaterial(mat)
	render.DrawScreenQuad()

	shader:SetPixelShaderConstant(0,CurTime(), EyePos():Unpack())
end )

hook.Add("RecompileShaders", shader:GetName(), CompileShaders)
hook.Add("NeedsDepthPass", shader:GetName(), function() DOFModeHack(true) return true end)
```

Normal from WDBuffer
---

![](https://i.imgur.com/gmEwYlw.png)

```vmt
WDDemo
{
}
```

```lua
if !EGSM or !(EGSM.Version >= 5) then return end -- DON'T FORGET TO CHECK
local function  CompileShaders()
shaderlib.CompileVertexShader("WDDemoVSH", 0, [==[
```
```h
#include "common_vs_fxc.h"
struct VS_INPUT
{
	float4 vPos					: POSITION;		// Position
	float4 vTexCoord				: TEXCOORD0;
};

struct VS_OUTPUT
{
	float4 projPosSetup	: POSITION;
	float4 vTexCoord				: TEXCOORD0;
};

VS_OUTPUT main( const VS_INPUT v )
{
	VS_OUTPUT o = (VS_OUTPUT)0;
	float4 vProjPos = mul( v.vPos, cViewProj );
	vProjPos.z = dot(  v.vPos, cViewProjZ );
  	o.projPosSetup = vProjPos;
	o.vTexCoord = v.vTexCoord;
	return o;
}
```
```lua
]==])

shaderlib.CompilePixelShader("WDDemoPSH", 0, [==[
```
```h
sampler WDBuffer : register(s0);

float4 eyepos_curtime : register(c0);

struct PS_IN
{
	float2 vTexCoord				: TEXCOORD0;
};

float3 normalFromWD(sampler WDBuffer, float2 vTexCoord)
{
	float4 wd = tex2D(WDBuffer,vTexCoord);

    float l2 = tex2D(WDBuffer, vTexCoord - float2(2,0) / SCR_S).w;
    float l1 = tex2D(WDBuffer, vTexCoord - float2(1,0) / SCR_S).w;
    float r1 = tex2D(WDBuffer, vTexCoord + float2(1,0) / SCR_S).w;
    float r2 = tex2D(WDBuffer, vTexCoord + float2(2,0) / SCR_S).w;
    float b2 = tex2D(WDBuffer, vTexCoord - float2(0,2) / SCR_S).w;
    float b1 = tex2D(WDBuffer, vTexCoord - float2(0,1) / SCR_S).w;
    float t1 = tex2D(WDBuffer, vTexCoord + float2(0,1) / SCR_S).w;
    float t2 = tex2D(WDBuffer, vTexCoord + float2(0,2) / SCR_S).w;
    
	float c0 = wd.w;
    float dl = abs(l1 * l2 / (2 * l2 - l1) - c0);
    float dr = abs(r1 * r2 / (2 * r2 - r1) - c0);
    float db = abs(b1 * b2 / (2 * b2 - b1) - c0);
    float dt = abs(t1 * t2 / (2 * t2 - t1) - c0);
    
    float3 ce = 1/wd.xyz;
					
    float3 dpdx = (db<dt) ?  ce - 1 / tex2D(WDBuffer, vTexCoord-float2(0,1) / SCR_S).xyz: 
							-ce + 1 / tex2D(WDBuffer, vTexCoord+float2(0,1) / SCR_S).xyz;
	
    float3 dpdy = (dl<dr) ?  ce - 1 / tex2D(WDBuffer, vTexCoord-float2(1,0) / SCR_S).xyz: 
							-ce + 1 / tex2D(WDBuffer, vTexCoord+float2(1,0) / SCR_S).xyz;
	
	return normalize(cross(dpdx,dpdy));
}

float4 main(PS_IN i ) : COLOR
{
	float3 normal = normalFromWD(WDBuffer, i.vTexCoord);
	return float4(normal, 1);
};
```
```lua
]==])
end
CompileShaders()

local shader = shaderlib.NewShader("WDDemo")
 
shader:SetPixelShader("WDDemoPSH")
shader:SetVertexShader("WDDemoVSH")

shader:SetParamDefValue(PARAM_BASETEXTURE, "_rt_ResolvedFullFrameDepth")
shader:BindTexture(0, PARAM_BASETEXTURE)

local mat = Material( "testmat" )

hook.Add("RenderScreenspaceEffects", shader:GetName(), function()
	shader:SetPixelShaderConstant(0,CurTime(), EyePos():Unpack())
	render.SetMaterial(mat)
	render.DrawScreenQuad(0,0,ScrW()/2,ScrH())
end )

hook.Add("RecompileShaders", shader:GetName(), CompileShaders)
hook.Add("NeedsDepthPass", shader:GetName(), function() DOFModeHack(true) return true end)
```