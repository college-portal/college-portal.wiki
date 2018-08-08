## [Asset](https://github.com/college-portal/college-portal/blob/edge/app/Models/Asset.php)

An Asset represents a files in the system that are not images. Every Asset belongs to an [AssetType](https://github.com/college-portal/college-portal/blob/edge/app/Models/AssetType.php). 

| Name	          | Data Type		| Description               |
|---------------|-----------|---------------------------|
| id	| int	| Auto-Incremented ID |
| owner_id	| int	| The ID of the model that owns the asset |
| asset_type_id	| int	| The ID of this model's asset_type |
| location	| string	| The URL location of the file |
| mime	| string	| The mime type of the file |
| size	| int	| The file size in bytes |
| created_at	| timestamp	| The time the asset was created |
| updated_at	| timestamp	| The last time the asset was updated |
| [type](https://github.com/college-portal/college-portal/blob/edge/app/Models/AssetType.php)	| Belongs To	| Every asset belongs to an asset_type |