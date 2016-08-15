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
            $table->integer('mobile',20)->unsigned();
            $table->integer('county_code',10)->unsigned();
            $table->string('county',20);
            $table->string('dist',20);
            $table->string('address',255);
            $table->integer('pay_money',20)->unsigned();
            $table->integer('pay_money_fee',20)->unsigned();
            $table->integer('pay_money_ship',20)->unsigned();
            $table->integer('pay_money_total',20)->unsigned();
            $table->enum('pay_money_type', ['atm', 'webatm', 'card_all','card_layaway']);
            $table->integer('pay_money_layaway',20)->unsigned()->default(0);;
            $table->enum('pay_ship_type', ['none', 'post', 'conven_store','home_deliver']);
            $table->string('pay_ship_name',255);
            $table->boolean('pay_status')->default(false);
            $table->boolean('check_pic_status')->default(false);
            $table->timestamps();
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
