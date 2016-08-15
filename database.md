<?php

use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateOrdersTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('orders', function (Blueprint $table) {
            $table->increments('id');
            $table->bigInteger('member_id');
            $table->bigInteger('bistro_id');
            $table->string('name',255);
            $table->string('phone',255);
            $table->timestamps();

id
member_id
bistro_id
name
phone
mobile
county
dist
address
pay_money
pay_money_fee
pay_money_ship
pay_money_total
pay_money_type
pay_ship_type
pay_status
check_pic_status

        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::drop('orders');
    }
}
