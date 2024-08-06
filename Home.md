# Welcome to the back wiki!

This is an API that is working in pair with the [Front](https://github.com/Melomania-be/front) web app.
This is an adonisJs v6 app, as such if any problem arise you are highly encouraged to look at their [documentation](https://docs.adonisjs.com/guides/preface/introduction).

## Introduction

This app is not using the view rendering functionalities of Adonis. It is only giving response in JSON format. The way adonisJs works can be mainly described like this : 

### App management with ace

Ace is an adonis command manager that will help you create files and manage [database migations](#database-migration). You can also create custom commands. You can have more informations [here](https://docs.adonisjs.com/guides/references/commands).

### Routing
You define routes and link them to the function of the controllers in 
> start/routes.ts.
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
### Database
#### Migration
The way we control the database is by creating migrations and by running them with the [ace](#app-management) utility. These migration defines all the columns, foreign keys, constraints that will be applied on a table.
```JavaScript
import { BaseSchema } from '@adonisjs/lucid/schema'

export default class extends BaseSchema {
  protected tableName = 'pieces'

  async up() {
    this.schema.createTable(this.tableName, (table) => {
      table.increments('id')
      table.string('name')
      table.string('opus')
      table.string('year_of_composition')
      table.integer('composer_id').unsigned().references('composers.id').onDelete('SET NULL')
      table
        .integer('type_of_piece_id')
        .unsigned()
        .references('type_of_pieces.id')
        .onDelete('SET NULL')
      table.integer('folder_id').unsigned().references('folders.id').onDelete('SET NULL')
      table.string('arranger')

      table.timestamp('created_at')
      table.timestamp('updated_at')
    })
  }

  async down() {
    this.schema.dropTable(this.tableName)
  }
}
```
These migration must be placed in the correct order of creation for them to be successful. Indeed a migration file name is composed of a number and the migration name. The upper file is named : 
> 1715944070079_create_pieces_table.ts

As such the reference to the table _folders_ imply that the name of the migration file must have a name number inferior to 1715944070079.
> 1715867146956_create_projects_table.ts

If you created migrations in the wrong order, no panic. You just need to change the numbers in the files name to match the order in which the tables must be created. The only thing that can be problematic is in the database. Indeed the database stores the migration in the table _adonis_schema_, this table helps running and re-running the migrations, if the migration file it knows is modified it is best to also change the filename in this table. In case you don't have any data in the database, you can also drop all the tables, it will reset the database and you will be able to run the migrations again.

#### Seeder

To have an admin account you can run the seeders using the the [ace](#app-management) utility. In our case the only seeder it has is an account seeder, used to create the default admin account.

## Digging deeper

1. [Routing](https://docs.adonisjs.com/guides/basics/routing)
2. [Validation](https://docs.adonisjs.com/guides/basics/validation) with [VineJs](https://vinejs.dev/docs/introduction)
3. [Controller](https://docs.adonisjs.com/guides/basics/controllers)
4. [Mails](https://docs.adonisjs.com/guides/digging-deeper/mail)
5. [Database](https://docs.adonisjs.com/guides/database/lucid) with [LucidJs](https://lucid.adonisjs.com/docs/introduction)
6. [Authentication](https://docs.adonisjs.com/guides/authentication/introduction) with [Access Tokens](https://docs.adonisjs.com/guides/authentication/access-tokens-guard)
7. [Middleware](https://docs.adonisjs.com/guides/basics/middleware)
8. [Environment](https://docs.adonisjs.com/guides/getting-started/environment-variables)

## Technologies used
1. Framework : [AdonisJs](https://docs.adonisjs.com/guides/preface/introduction).
2. ORM : [LucidJs](https://lucid.adonisjs.com/docs/introduction)
3. Validators : [VineJs](https://vinejs.dev/docs/introduction)

Whatever package is not mentioned in the list above and seems important is likely to be found in adonisJs as they build package on top of well-known packages. 

## Contact

The project was thought and designed by [melian-e](https://github.com/melian-e) if you have any question, contact him.