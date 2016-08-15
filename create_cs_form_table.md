<?php

use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateCsFormsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('cs_forms', function (Blueprint $table) {
            $table->increments('id');
            $table->bigInteger('order_id');
            $table->bigInteger('member_id');
            $table->bigInteger('bistro_id');
            $table->enum('cs_type', ['other', 'use', 'pay','opinion','comment','refund'])->default('other');
            $table->text('content');
            $table->integer('headler_id',20)->unsigned()->default(1);
            $table->enum('status', ['new', 'open', 'handle','pend','close'])->default('new');
            $table->integer('priority',20)->unsigned()->default(3);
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
        Schema::drop('cs_forms');
    }
}
