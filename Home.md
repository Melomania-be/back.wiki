# Welcome to the back wiki!

This is an API that is working in pair with the [Front](https://github.com/Melomania-be/front) web app.
This is an adonisJs v6 app, as such if any problem arise you are highly encouraged to look at their [documentation](https://docs.adonisjs.com/guides/preface/introduction).

## Introduction

This app is not using the view rendering functionalities of Adonis. It is only giving response in JSON format. The way adonisJs works can be mainly described like this : 

### App management

You will mainly use ace, an adonis command manager that will help you create files and manager database migations. You can also create custom commands. You can have more informations [here](https://docs.adonisjs.com/guides/references/commands).

### Routing
You define routes and link them to the function of the controllers.
```JavaScript
import router from '@adonisjs/core/services/router'

const PiecesController = () => import('#controllers/pieces_controller')

router.get('/piece', [PiecesController, 'getAll'])
```

### Controller

You process the data received if the is any and use the models that link this app to the database.
```JavaScript
import Piece from '#models/piece'
import { HttpContext } from '@adonisjs/core/http'

export default class PiecesController {
  async getAll(ctx: HttpContext) {
    return await Piece.query()
      .preload('sections')
      .preload('typeOfPiece')
      .preload('composer')
      .preload('folder')
  }
}
```

### Model

The model links a database row to an object in our app
```JavaScript
import { DateTime } from 'luxon'
import { BaseModel, belongsTo, column, manyToMany } from '@adonisjs/lucid/orm'
import Composer from '#models/composer'
import TypeOfPiece from '#models/type_of_piece'
import Folder from '#models/folder'
import type { BelongsTo } from '@adonisjs/lucid/types/relations'
import type { ManyToMany } from '@adonisjs/lucid/types/relations'
import Project from '#models/project'

export default class Piece extends BaseModel {
  @column({ isPrimary: true })
  declare id: number

  @column()
  declare name: string

  ...

  @belongsTo(() => Folder, {
    foreignKey: 'folder_id',
  })
  declare folder: BelongsTo<typeof Folder>

  @column()
  declare arranger: string | null

  @column.dateTime({ autoCreate: true })
  declare createdAt: DateTime

  @column.dateTime({ autoCreate: true, autoUpdate: true })
  declare updatedAt: DateTime
}
```

## Digging deeper

1. [Routing](https://github.com/Melomania-be/back/wiki/Routing)
2. [Validators](https://github.com/Melomania-be/back/wiki/Validators)
3. [Controller](https://github.com/Melomania-be/back/wiki/Controller)
4. [Mails](https://github.com/Melomania-be/back/wiki/Mails)
5. [Database](https://github.com/Melomania-be/back/wiki/Database)
6. [Authentication](https://github.com/Melomania-be/back/wiki/Authentication)
7. [Middleware](https://github.com/Melomania-be/back/wiki/Middleware)
8. [Environment](https://github.com/Melomania-be/back/wiki/Environment)