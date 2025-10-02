# `DbConstants`
- Khi đặt tên cột trong `DbConstants`, hạn chế đặt tên quá rút gọn. Ví dụ: `name`, `description`, `code`, `content`... Chú trọng nhiều hơn vào ngữ cảnh. Ví dụ 1 lỗi của t trong bảng `Message`: có 1 cái cột là `content` nên đổi tên thành `message_content`. Những trường hợp không cần đặt tên theo ngữ cảnh:
  - Cột đó đã rất rõ ràng về ý nghĩa: `uploaded_by`
  - Cột đó thuộc về một tính năng duy nhất: `email_verified` (dùng trong `User`)
- Đối với những cột rõ ràng về ý nghĩa thì thường có thể tái sử dụng check phần `Audit` để thấy.
- Khi đặt tên cho index thì theo format sau: `idx_<tên bảng>_<loại index>_<tên cột>`. Ví dụ: `idx_user_unique_username`. 3 loại index phổ biến: `primary`, `unique`, `normal`. Thường cái `primary` index thì sql tự đánh cho mình nên ko cần đánh nên chỉ xuất hiện 2 loại là `normal` và `unique` thôi
# TypeORM Relationship
Ví dụ về cách để nối bảng trong `TypeORM`:

```typescript
@Entity(TableName.Channel)
export class ChannelEntity {

    @Column({ name: ColumnName.Channel.groupId })
    groupId: string;

    @ManyToOne(() => GroupEntity)
    @JoinColumn({ name: ColumnName.Channel.groupId, referencedColumnName: ColumnName.Group.id })
    group: GroupEntity;

}
```
Đọc thêm [ở đây](https://typeorm.io/docs/relations/relations/)

**Những lưu ý quan trọng**:
- Trong đa số trường hợp, chúng ta **_KHÔNG CẦN_** đến `OneToMany` và `ManyToMany` vì 2 cái relation này không tối ưu khi ứng dụng scale lên.
- Mặc dù chúng ta có thiết lập relation ở trong code nhưng khi chạy migrtion, chúng ta sẽ xóa toàn bộ những cái relation ấy đi.

Ví dụ:
_File migration gốc:_
```typescript
export class Migration1759124291013 implements MigrationInterface {
    name = 'Migration1759124291013'

    public async up(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`CREATE TABLE \`message\` (\`message_id\` varchar(36) NOT NULL, \`channel_id\` varchar(255) NOT NULL, \`thread_id\` varchar(255) NULL, \`parent_message_id\` varchar(255) NULL, \`content\` text NOT NULL, \`created_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6), \`updated_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6), \`deleted_at\` datetime NULL, \`sender_id\` varchar(255) NOT NULL, PRIMARY KEY (\`message_id\`)) ENGINE=InnoDB`);
        await queryRunner.query(`CREATE TABLE \`group\` (\`group_id\` varchar(36) NOT NULL, \`name\` varchar(200) NOT NULL, \`description\` text NULL, \`avatar\` varchar(255) NULL, \`created_by\` varchar(255) NOT NULL, \`created_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6), \`updated_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6), \`is_active\` tinyint NOT NULL DEFAULT 1, INDEX \`idx_group_name\` (\`name\`), PRIMARY KEY (\`group_id\`)) ENGINE=InnoDB`);
        // Relation nằm ở đây
        await queryRunner.query(`ALTER TABLE \`message\` ADD CONSTRAINT \`FK_c0ab99d9dfc61172871277b52f6\` FOREIGN KEY (\`sender_id\`) REFERENCES \`user\`(\`user_id\`) ON DELETE NO ACTION ON UPDATE NO ACTION`);
    }

    public async down(queryRunner: QueryRunner): Promise<void> {
        // Relation nằm ở đây
        await queryRunner.query(`ALTER TABLE \`message\` DROP FOREIGN KEY \`FK_c0ab99d9dfc61172871277b52f6\``);
        await queryRunner.query(`DROP INDEX \`idx_group_name\` ON \`group\``);
        await queryRunner.query(`DROP TABLE \`group\``);
        await queryRunner.query(`DROP TABLE \`message\``);
    }

}
```
_File migration sau khi xóa relation:_
```typescript
export class Migration1759124291013 implements MigrationInterface {
    name = 'Migration1759124291013'

    public async up(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`CREATE TABLE \`message\` (\`message_id\` varchar(36) NOT NULL, \`channel_id\` varchar(255) NOT NULL, \`thread_id\` varchar(255) NULL, \`parent_message_id\` varchar(255) NULL, \`content\` text NOT NULL, \`created_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6), \`updated_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6), \`deleted_at\` datetime NULL, \`sender_id\` varchar(255) NOT NULL, PRIMARY KEY (\`message_id\`)) ENGINE=InnoDB`);
        await queryRunner.query(`CREATE TABLE \`group\` (\`group_id\` varchar(36) NOT NULL, \`name\` varchar(200) NOT NULL, \`description\` text NULL, \`avatar\` varchar(255) NULL, \`created_by\` varchar(255) NOT NULL, \`created_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6), \`updated_at\` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6), \`is_active\` tinyint NOT NULL DEFAULT 1, INDEX \`idx_group_name\` (\`name\`), PRIMARY KEY (\`group_id\`)) ENGINE=InnoDB`);
    }

    public async down(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`DROP INDEX \`idx_group_name\` ON \`group\``);
        await queryRunner.query(`DROP TABLE \`group\``);
        await queryRunner.query(`DROP TABLE \`message\``);
    }

}
```
- **KHÔNG** sử dụng `lazy` relation
- Cách để join bảng khi query với TypeORM:
```typescript
this.messageRepo.find({
  order: {
    createdAt: "DESC",
  },
  relations: {
    sender: true,
  },
});
```